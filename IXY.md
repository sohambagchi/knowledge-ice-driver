# IXY — Userspace Architecture Map

> Comprehensive index into the IXY userspace network driver framework.
> All paths are relative to `code_refs/ixy/src/` unless otherwise noted.
> IXY implements drivers for ixgbe (Intel 82599) and virtio; the ixgbe driver
> is the primary reference for building a userspace E810 driver.

---

## Table of Contents

1. [PCIe & VFIO Memory Mapping](#1-pcie--vfio-memory-mapping)
2. [DMA Memory Management](#2-dma-memory-management)
3. [The Polling Loop & Concurrency](#3-the-polling-loop--concurrency)

---

## 1. PCIe & VFIO Memory Mapping

### 1.1 VFIO Container/Group/Device Setup

**Primary function:** `[libixy-vfio.c] -> vfio_init()` (lines 223-284)

The complete VFIO initialization sequence:

| Step | Operation | File:Line | Syscall/ioctl | Details |
|---|---|---|---|---|
| 1 | Resolve IOMMU group | libixy-vfio.c:228-241 | `stat()`, `readlink()` | Reads `/sys/bus/pci/devices/<addr>/iommu_group` symlink, extracts numeric group ID |
| 2 | Open VFIO container | libixy-vfio.c:248 | `open("/dev/vfio/vfio", O_RDWR)` | Created once, stored in global `VFIO_CONTAINER_FILE_DESCRIPTOR` (memory.c:20) |
| 3 | Check API version | libixy-vfio.c:252 | `ioctl(cfd, VFIO_GET_API_VERSION)` | Must return `VFIO_API_VERSION` |
| 4 | Check IOMMU type | libixy-vfio.c:255 | `ioctl(cfd, VFIO_CHECK_EXTENSION, VFIO_TYPE1_IOMMU)` | Must return 1 |
| 5 | Open VFIO group | libixy-vfio.c:259-260 | `open("/dev/vfio/<gid>", O_RDWR)` | Group fd |
| 6 | Check group viable | libixy-vfio.c:263-265 | `ioctl(gfd, VFIO_GROUP_GET_STATUS, &status)` | Checks `VFIO_GROUP_FLAGS_VIABLE` — all devices in group must be bound to vfio-pci |
| 7 | Add group to container | libixy-vfio.c:268 | `ioctl(gfd, VFIO_GROUP_SET_CONTAINER, &cfd)` | Associates group with container |
| 8 | Set IOMMU type | libixy-vfio.c:274 | `ioctl(cfd, VFIO_SET_IOMMU, VFIO_TYPE1_IOMMU)` | Only on first setup; must be after group is added |
| 9 | Get device fd | libixy-vfio.c:278 | `ioctl(gfd, VFIO_GROUP_GET_DEVICE_FD, pci_addr)` | `pci_addr` = string like "0000:03:00.0" |
| 10 | Enable DMA | libixy-vfio.c:281 | `vfio_enable_dma(vfio_fd)` | Sets Bus Master Enable in PCI Command Register |

**Error handling:** Every ioctl/syscall is wrapped in `check_err()` (`[log.h:35-45]`),
which on failure prints `[ERROR] file:line func(): Failed to <op>: <strerror>` and calls
`exit(err)`. Fatal-on-any-failure — no recovery paths.

**Container reuse:** The container fd is global and created exactly once. Tracked by
`VFIO_CONTAINER_FILE_DESCRIPTOR` (`[memory.c:20]`, initialized to -1) and a `firstsetup`
flag. The accessors `get_vfio_container()` / `set_vfio_container()` are at `[memory.c:147-153]`.

**Userspace note:** For Rust, this maps directly to unsafe syscall wrappers. The VFIO
ioctl sequence is strictly ordered — container must exist before group association, group
must be associated before IOMMU setup, IOMMU must be set before device fd acquisition.

### 1.2 BAR Mapping

IXY supports two paths for mapping BAR0 into userspace:

#### VFIO Path: `[libixy-vfio.c] -> vfio_map_region()` (lines 287-296)

```
Step 1 — Query region info (line 290):
    struct vfio_region_info region_info = {.argsz = sizeof(region_info)};
    region_info.index = VFIO_PCI_BAR0_REGION_INDEX;  // = 0
    ioctl(vfio_fd, VFIO_DEVICE_GET_REGION_INFO, &region_info);
    // Returns: region_info.size, region_info.offset

Step 2 — mmap (line 295):
    mmap(NULL, region_info.size, PROT_READ | PROT_WRITE,
         MAP_SHARED, vfio_fd, region_info.offset)
```

- `addr`: NULL (kernel chooses)
- `length`: `region_info.size` (from ioctl)
- `prot`: `PROT_READ | PROT_WRITE`
- `flags`: `MAP_SHARED`
- `fd`: VFIO device fd
- `offset`: `region_info.offset` (kernel-provided BAR mmap offset)
- Returns: `uint8_t*` — the BAR0 base pointer

**Caller:** `[driver/ixgbe.c:564]` → `dev->addr = vfio_map_region(dev->ixy.vfio_fd, VFIO_PCI_BAR0_REGION_INDEX)`

#### Sysfs Path: `[pci.c] -> pci_map_resource()` (lines 41-53)

```
path = /sys/bus/pci/devices/<addr>/resource0
remove_driver(pci_addr)          // line 45 — unbind kernel driver
enable_dma(pci_addr)             // line 46 — set Bus Master Enable
fd = open(path, O_RDWR)         // line 47
fstat(fd, &stat)                 // line 49 — get BAR size
mmap(NULL, stat.st_size, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0)
close(fd)                        // line 51 — fd can close after mmap
```

**Caller:** `[driver/ixgbe.c:569]` → `dev->addr = pci_map_resource(pci_addr)`

**Storage:** The mapped BAR0 pointer is stored as `uint8_t* addr` in
`struct ixgbe_device` (`[driver/ixgbe.h:10]`).

### 1.3 DMA Mapping via VFIO IOMMU

**Function:** `[libixy-vfio.c] -> vfio_map_dma()` (lines 299-310)

```c
uint64_t vfio_map_dma(void* vaddr, uint32_t size) {
    uint64_t iova = (uint64_t) vaddr;   // IOVA = virtual address (identity mapping!)
    struct vfio_iommu_type1_dma_map dma_map = {
        .vaddr = (uint64_t) vaddr,
        .iova  = iova,
        .size  = size < MIN_DMA_MEMORY ? MIN_DMA_MEMORY : size,  // min 4096
        .argsz = sizeof(dma_map),
        .flags = VFIO_DMA_MAP_FLAG_READ | VFIO_DMA_MAP_FLAG_WRITE
    };
    ioctl(get_vfio_container(), VFIO_IOMMU_MAP_DMA, &dma_map);
    return iova;
}
```

**Key design:** IOVA is identity-mapped to the process virtual address (line 300).
The device sees IOVAs that equal the process's virtual addresses. This is the simplest
possible IOVA strategy — no translation table needed in userspace.

- `MIN_DMA_MEMORY` = 4096 (`[libixy-vfio.c:25]`) — can't map less than a page
- Both READ + WRITE flags — bidirectional DMA
- ioctl target: the **container** fd, not the device fd

**DMA unmap:** `[libixy-vfio.c] -> vfio_unmap_dma()` (lines 313-327) —
`ioctl(cfd, VFIO_IOMMU_UNMAP_DMA, &dma_unmap)`

### 1.4 Register Access Abstractions

All defined in `[driver/device.h]`. These are the functions you must replicate for
your E810 driver.

#### `set_reg32()` — `[driver/device.h:100-103]`

```c
static inline void set_reg32(uint8_t* addr, int reg, uint32_t value) {
    __asm__ volatile ("" : : : "memory");               // compiler barrier
    *((volatile uint32_t*) (addr + reg)) = value;       // MMIO write
}
```

#### `get_reg32()` — `[driver/device.h:105-108]`

```c
static inline uint32_t get_reg32(const uint8_t* addr, int reg) {
    __asm__ volatile ("" : : : "memory");               // compiler barrier
    return *((volatile uint32_t*) (addr + reg));        // MMIO read
}
```

#### `set_flags32()` — `[driver/device.h:110-112]`

Read-modify-write: `set_reg32(addr, reg, get_reg32(addr, reg) | flags)`

#### `clear_flags32()` — `[driver/device.h:114-116]`

Read-modify-write: `set_reg32(addr, reg, get_reg32(addr, reg) & ~flags)`

#### `wait_clear_reg32()` — `[driver/device.h:118-126]`

Polls until specified bits are cleared, with `usleep(10000)` between polls.

#### `wait_set_reg32()` — `[driver/device.h:128-136]`

Polls until specified bits are set.

**Memory ordering rationale** (comment at `[driver/device.h:94-98]`):

> *"this code looks like it's in need of some memory barrier intrinsics, but
> that's apparently not needed on x86. dpdk has release/acquire memory order
> calls before/after the memory accesses, but they are defined as simple compiler
> barriers (i.e., the same empty asm with dependency on memory as here) on x86"*

The ordering mechanism is:
1. **`volatile` qualifier** on the dereferenced pointer — prevents compiler from
   optimizing away or reordering the MMIO access
2. **`__asm__ volatile ("" : : : "memory")`** — compiler barrier prevents reordering
   of surrounding memory operations across this point

On x86, stores to MMIO (uncacheable/UC memory) are not reordered by the CPU relative
to other UC accesses. No hardware memory barriers (`mfence`/`sfence`) are needed.

**For Rust:** Use `core::ptr::write_volatile` / `core::ptr::read_volatile` combined
with `core::sync::atomic::compiler_fence(Ordering::SeqCst)`. Alternatively, use
`std::sync::atomic::fence(Ordering::Release)` before doorbell writes for portability
beyond x86.

### 1.5 PCI Configuration Space Access

#### Bus Master Enable (DMA Enable)

**Sysfs path:** `[pci.c] -> enable_dma()` (lines 26-39)
```
open /sys/bus/pci/devices/<addr>/config (O_RDWR)
lseek(fd, 4, SEEK_SET)         // PCI Command Register at offset 4
read(fd, &dma, 2)              // read 16-bit command register
dma |= 1 << 2                  // set bit 2 = Bus Master Enable
lseek(fd, 4, SEEK_SET)
write(fd, &dma, 2)             // write back
```

**VFIO path:** `[libixy-vfio.c] -> vfio_enable_dma()` (lines 27-40)
```
Query VFIO_PCI_CONFIG_REGION_INDEX via VFIO_DEVICE_GET_REGION_INFO (line 35)
pread(vfio_fd, &dma, 2, conf_reg.offset + 4)     // Read Command Register
dma |= 1 << 2                                     // Bus Master Enable
pwrite(vfio_fd, &dma, 2, conf_reg.offset + 4)    // Write back
```

Both paths set bit 2 of PCI Command Register (offset 4) per PCIe spec §7.5.1.1.

#### Driver Unbind: `[pci.c] -> remove_driver()` (lines 12-24)

Writes the PCI address string to `/sys/bus/pci/devices/<addr>/driver/unbind`.
Only used in the non-VFIO sysfs path. For VFIO, the device must already be bound
to `vfio-pci` externally before the driver starts.

#### Device ID Reading: `[driver/device.c] -> ixy_init()` (lines 8-28)

```
config = pci_open_resource(pci_addr, "config", O_RDONLY)  // line 14
vendor_id = read_io16(config, 0)                           // offset 0
device_id = read_io16(config, 2)                           // offset 2
class_id  = read_io32(config, 8) >> 24                     // offset 8, top byte
close(config)
```

For E810: vendor_id = `0x8086`, device_id = `0x1593` (or variant), class_id = `0x02`.

### 1.6 Device Abstraction (Vtable Pattern)

**Base struct:** `[driver/device.h] -> struct ixy_device` (lines 38-53)

```c
struct ixy_device {
    const char* pci_addr;
    const char* driver_name;
    uint16_t num_rx_queues;
    uint16_t num_tx_queues;
    // --- vtable (function pointers) ---
    uint32_t (*rx_batch)(struct ixy_device*, uint16_t, struct pkt_buf*[], uint32_t);
    uint32_t (*tx_batch)(struct ixy_device*, uint16_t, struct pkt_buf*[], uint32_t);
    void     (*read_stats)(struct ixy_device*, struct device_stats*);
    void     (*set_promisc)(struct ixy_device*, bool);
    uint32_t (*get_link_speed)(const struct ixy_device*);
    struct mac_address (*get_mac_addr)(const struct ixy_device*);
    void     (*set_mac_addr)(struct ixy_device*, struct mac_address);
    // --- VFIO state ---
    bool vfio;
    int  vfio_fd;                // VFIO device fd
    struct interrupts interrupts;
};
```

**Driver-specific struct (embedding pattern):**

```c
// [driver/ixgbe.h:8-13]
struct ixgbe_device {
    struct ixy_device ixy;    // MUST be first member
    uint8_t* addr;            // mmap'd BAR0 pointer
    void* rx_queues;
    void* tx_queues;
};
```

**Upcasting macro:** `[driver/ixgbe.h:15]`
```c
#define IXY_TO_IXGBE(ixy_device) container_of(ixy_device, struct ixgbe_device, ixy)
```

`container_of` is defined at `[driver/device.h:33-36]` — adapted from Linux kernel.

**Vtable population:** `[driver/ixgbe.c:544-550]` in `ixgbe_init()`:
```c
dev->ixy.rx_batch      = ixgbe_rx_batch;
dev->ixy.tx_batch      = ixgbe_tx_batch;
dev->ixy.read_stats    = ixgbe_read_stats;
dev->ixy.set_promisc   = ixgbe_set_promisc;
dev->ixy.get_link_speed = ixgbe_get_link_speed;
dev->ixy.get_mac_addr  = ixgbe_get_mac_addr;
dev->ixy.set_mac_addr  = ixgbe_set_mac_addr;
```

**Dispatch (public API):** `[driver/device.h:58-92]` — `static inline` wrappers:
```c
static inline uint32_t ixy_rx_batch(...) { return dev->rx_batch(...); }
static inline uint32_t ixy_tx_batch(...) { return dev->tx_batch(...); }
// etc.
```

**Factory function:** `[driver/device.c] -> ixy_init()` (lines 8-28)
- Reads PCI vendor/device/class IDs
- Dispatches to `virtio_init()` (if vendor `0x1af4`) or `ixgbe_init()` (fallback)
- Returns `struct ixy_device*` (pointer to embedded `ixy` member)

**For Rust:** Replace the C vtable with a trait (`trait IxyDevice`) with methods for
`rx_batch`, `tx_batch`, `read_stats`, etc. The driver-specific struct implements the
trait. The `container_of` pattern becomes unnecessary — Rust traits handle dispatch natively.

### 1.7 Complete VFIO Initialization Call Graph

```
ixy_init()                             [device.c:8]
  ├── pci_open_resource("config")      [device.c:14]     — vendor/device/class IDs
  └── ixgbe_init()                     [ixgbe.c:513]
      ├── stat iommu_group             [ixgbe.c:531-533] — detect VFIO availability
      ├── vfio_init()                  [libixy-vfio.c:223]
      │   ├── readlink iommu_group     [line 236]
      │   ├── open /dev/vfio/vfio      [line 248]        — container fd
      │   ├── VFIO_GET_API_VERSION     [line 252]
      │   ├── VFIO_CHECK_EXTENSION     [line 255]        — Type1 IOMMU
      │   ├── open /dev/vfio/<gid>     [line 260]        — group fd
      │   ├── VFIO_GROUP_GET_STATUS    [line 264]        — check viable
      │   ├── VFIO_GROUP_SET_CONTAINER [line 268]
      │   ├── VFIO_SET_IOMMU           [line 274]        — Type1
      │   ├── VFIO_GROUP_GET_DEVICE_FD [line 278]        — device fd
      │   └── vfio_enable_dma()        [line 281]
      │       ├── VFIO_DEVICE_GET_REGION_INFO (config)   [line 35]
      │       └── pread/pwrite PCI Command Register      [lines 37-39]
      ├── populate vtable              [ixgbe.c:544-550]
      ├── vfio_map_region(BAR0)        [ixgbe.c:564]
      │   ├── VFIO_DEVICE_GET_REGION_INFO                [libixy-vfio.c:290]
      │   └── mmap()                                     [libixy-vfio.c:295]
      ├── setup_interrupts()           [ixgbe.c:566]
      └── reset_and_init()             [ixgbe.c:573]
          ├── init_rx()                [ixgbe.c:310]
          │   └── memory_allocate_dma()                  [memory.c:44]
          │       ├── mmap(MAP_HUGETLB)                  [memory.c:48]
          │       └── vfio_map_dma()                     [memory.c:50]
          │           └── VFIO_IOMMU_MAP_DMA             [libixy-vfio.c:308]
          └── init_tx()                [ixgbe.c:395]
              └── same DMA allocation pattern
```

---

## 2. DMA Memory Management

### 2.1 Hugepage Allocation

**Primary function:** `[memory.c] -> memory_allocate_dma()` (lines 44-86)

Two paths selected by `VFIO_CONTAINER_FILE_DESCRIPTOR != -1`:

#### VFIO Path (anonymous hugepages) — lines 45-55

```c
mmap(NULL, size, PROT_READ | PROT_WRITE,
     MAP_SHARED | MAP_ANONYMOUS | MAP_HUGETLB | MAP_HUGE_2MB, -1, 0)
```

- **Anonymous** hugepages — no backing file, no filesystem mount needed
- fd = `-1`, offset = `0`
- Hugepage size: **2MB** (`MAP_HUGE_2MB`)
- Physical contiguity NOT required — IOMMU handles remapping
- Returns `struct dma_memory { .virt = vaddr, .phy = iova }` (line 54)
- The `.phy` field is the **IOVA** (= virtual address), not a physical address

#### Non-VFIO Path (hugetlbfs file-backed) — lines 56-85

```c
// Size rounded up to 2MB boundary (lines 61-63)
// File: /mnt/huge/ixy-<pid>-<id> (line 71)
fd = open(path, O_CREAT | O_RDWR, S_IRWXU)      // line 73
ftruncate(fd, size)                                // line 74
mmap(NULL, size, PROT_READ | PROT_WRITE,
     MAP_SHARED | MAP_HUGETLB, fd, 0)             // line 75
mlock(virt_addr, size)                             // line 77 — pin memory
close(fd)                                          // line 79
unlink(path)                                       // line 80 — temp file
// .phy = virt_to_phys(virt_addr)                  // line 83 — real physical address
```

**Hugepage constants:** `[memory.h:12-13]`
```c
#define HUGE_PAGE_BITS 21
#define HUGE_PAGE_SIZE (1 << HUGE_PAGE_BITS)  // 2_097_152 = 2MiB
```

**Contiguity constraint:** Non-VFIO path (line 64-67): if `require_contiguous && size > HUGE_PAGE_SIZE`,
it errors out. Physical contiguity is only guaranteed within a single 2MB hugepage.
With VFIO/IOMMU, contiguity is not needed — the IOMMU provides scatter-gather.

**Unique filenames:** `[memory.c:69]` uses `__sync_fetch_and_add(&huge_pg_id, 1)`
for thread-safe filename generation. This is the only atomic operation in the codebase.

### 2.2 Virtual to Physical Address Translation

**Function:** `[memory.c] -> virt_to_phys()` (lines 23-36, static)

```c
static uintptr_t virt_to_phys(void* virt) {
    long pagesize = sysconf(_SC_PAGESIZE);                              // 4096 typically
    int fd = open("/proc/self/pagemap", O_RDONLY);
    lseek(fd, (uintptr_t)virt / pagesize * sizeof(uintptr_t), SEEK_SET);
    uintptr_t phy = 0;
    read(fd, &phy, sizeof(phy));                                        // read 8-byte entry
    close(fd);
    return (phy & 0x7fffffffffffffULL) * pagesize + ((uintptr_t)virt) % pagesize;
}
```

**Bit manipulation** (line 35):
- `phy & 0x7fffffffffffffULL` — extracts bits 0-54 (Page Frame Number)
- Bit 55: soft-dirty, bits 56-60: reserved, bit 61: file/shared, bit 62: swapped, bit 63: present
- PFN * pagesize = physical page base address
- Add within-page offset: `virt % pagesize`

**VFIO integration:** When VFIO is active, `virt_to_phys()` is **never called** for
DMA memory. Instead, `vfio_map_dma()` returns IOVA = vaddr (identity mapping).
The mempool stores IOVAs in `buf_addr_phy` fields.

**For Rust:** This function requires `CAP_SYS_ADMIN` or running as root to read
`/proc/self/pagemap`. With VFIO, you avoid this entirely since the IOMMU maps
virtual addresses to IOVAs without needing physical addresses.

### 2.3 Memory Pool (Mempool) Structure

**Struct:** `[memory.h] -> struct mempool` (lines 31-40)

```c
struct mempool {
    void*    base_addr;         // virtual address of DMA backing memory
    uint32_t buf_size;          // size per entry (default 2048)
    uint32_t num_entries;       // total packet buffer count
    uint32_t free_stack_top;    // stack pointer into free_stack[]
    uint32_t free_stack[];      // flexible array: stack of free entry indices
};
```

**Allocation:** `[memory.c] -> memory_allocate_mempool()` (lines 92-121)

1. Default `entry_size` = 2048 if 0 passed (line 93)
2. Entry size must divide 2MB evenly in non-VFIO mode (line 96-98) — prevents
   entries from straddling hugepage boundaries
3. `malloc(sizeof(mempool) + num_entries * sizeof(uint32_t))` — struct + stack (line 99)
4. `memory_allocate_dma(num_entries * entry_size, false)` — DMA backing memory (line 100)
5. Initialize `free_stack_top = num_entries` (stack starts full, line 103)
6. For each entry (lines 105-119):
   - Compute entry address: `base_addr + i * entry_size` (line 107)
   - `free_stack[i] = i` — all entries start free (line 106)
   - VFIO: `buf->buf_addr_phy = (uintptr_t)buf` — IOVA = vaddr (line 110)
   - Non-VFIO: `buf->buf_addr_phy = virt_to_phys(buf)` — real phys addr (line 114)
   - `buf->mempool_idx = i` — for O(1) return (line 116)
   - `buf->mempool = mempool` — backpointer (line 117)

**Layout in memory:** Entries are contiguous in the DMA region, each `buf_size` (2048)
bytes apart. Since 2048 divides 2MB evenly (1024 entries/hugepage), entries never cross
hugepage boundaries.

### 2.4 Packet Buffer Structure

**Struct:** `[memory.h] -> struct pkt_buf` (lines 16-24)

```
 Offset  Field            Type        Size   Notes
 ──────  ───────────────  ──────────  ────   ────────────────────────────────
 0x00    buf_addr_phy     uintptr_t   8B     Physical/IOVA address for NIC DMA
 0x08    mempool          mempool*    8B     Backpointer to owning pool
 0x10    mempool_idx      uint32_t    4B     Index in pool (for O(1) free)
 0x14    size             uint32_t    4B     Packet data length
 0x18    head_room        uint8_t[]   40B    Headroom before data (SIZE_PKT_BUF_HEADROOM=40)
 0x40    data[]           uint8_t[]   var    Actual packet data (__attribute__((aligned(64))))
```

**Compile-time assertions** (`[memory.h:26-28]`):
```c
static_assert(sizeof(struct pkt_buf) == 64, "pkt_buf too large");
static_assert(offsetof(struct pkt_buf, data) == 64, "data at unexpected position");
```

**Critical layout properties:**
- The metadata header is **exactly 64 bytes** (one cache line on x86-64)
- `data[]` starts at **offset 64** — the second cache line
- `__attribute__((aligned(64)))` on `data` enforces cache-line alignment
- NIC DMA touches only `data[]` and beyond; CPU metadata is on a separate cache line
- **No false sharing** between CPU-accessed metadata and NIC DMA region

**NIC-visible address for DMA:**
```c
buf->buf_addr_phy + offsetof(struct pkt_buf, data)    // = buf_addr_phy + 64
```
Used at:
- Rx descriptor setup: `[driver/ixgbe.c:297]` and `[driver/ixgbe.c:696]`
- Tx descriptor setup: `[driver/ixgbe.c:808]`

**For Rust:** Use `#[repr(C, align(64))]` on the packet buffer struct. The `data`
field can be a zero-sized marker with `#[repr(C)]` layout guarantees, or use a
`MaybeUninit<[u8; MTU]>` at offset 64. Ensure the DMA address calculation accounts
for the 64-byte header offset.

### 2.5 Free List (O(1) Alloc/Free Stack)

**Alloc batch:** `[memory.c] -> pkt_buf_alloc_batch()` (lines 123-133)

```c
for (uint32_t i = 0; i < num_bufs; i++) {
    uint32_t entry_id = mempool->free_stack[--mempool->free_stack_top];  // pop
    bufs[i] = (struct pkt_buf*)(mempool->base_addr + entry_id * mempool->buf_size);
}
```

**Free:** `[memory.c] -> pkt_buf_free()` (lines 141-144)

```c
mempool->free_stack[mempool->free_stack_top++] = buf->mempool_idx;  // push
```

**Single alloc convenience:** `[memory.c] -> pkt_buf_alloc()` (lines 135-139)
— calls `pkt_buf_alloc_batch` with count=1.

**Not thread-safe.** Comment at `[memory.c:88-90]`:
> *"this is currently not yet thread-safe, i.e., a pool can only be used by
> one thread, this means a packet can only be sent/received by a single thread"*

Comment at `[memory.h:36]` suggests a lock-free queue/stack would fix this.

**For Rust:** Replace with an `AtomicU32` stack pointer and `AtomicU32` entries
for lock-free thread safety, or use a per-queue pool with single-threaded access
(matching the single-producer/single-consumer queue model).

### 2.6 Hot Path Memory Operations

#### Rx Path — Buffer Allocation During Receive

**Function:** `[driver/ixgbe.c] -> ixgbe_rx_batch()` (lines 656-737)

Per received packet in inner loop (lines 674-706):

| Step | Line | Operation |
|---|---|---|
| 1 | 684 | `buf = queue->virtual_addresses[rx_index]` — get old buffer pointer |
| 2 | 685 | `buf->size = desc.wb.upper.length` — set received packet size |
| 3 | 689 | `new_buf = pkt_buf_alloc(queue->mempool)` — **hot path alloc (O(1) stack pop)** |
| 4 | 696 | `desc_ptr->read.pkt_addr = new_buf->buf_addr_phy + offsetof(pkt_buf, data)` — write new DMA addr |
| 5 | 698 | `queue->virtual_addresses[rx_index] = new_buf` — update tracking |
| 6 | 699 | `bufs[buf_index] = buf` — return old buffer to caller |

After loop:
- Line 711: `set_reg32(dev->addr, IXGBE_RDT(queue_id), last_rx_index)` — advance tail

#### Tx Path — Buffer Free After Completion

**Function:** `[driver/ixgbe.c] -> ixgbe_tx_batch()` (lines 743-821)

Tx cleanup (lines 756-791):

| Step | Line | Operation |
|---|---|---|
| 1 | 762 | Check `cleanable >= TX_CLEAN_BATCH` (32) — batch threshold |
| 2 | 774 | Check DD bit on last descriptor of batch |
| 3 | 778 | `pkt_buf_free(buf)` — **hot path free (O(1) stack push)** in loop |

Tx submission (lines 796-817):

| Step | Line | Operation |
|---|---|---|
| 1 | 804 | `queue->virtual_addresses[tx_index] = buf` — store for later cleanup |
| 2 | 808 | `txd->read.buffer_addr = buf->buf_addr_phy + offsetof(pkt_buf, data)` — DMA addr |
| 3 | 820 | `set_reg32(dev->addr, IXGBE_TDT(queue_id), queue->tx_index)` — doorbell |

#### Initial Rx Ring Fill

**Function:** `[driver/ixgbe.c] -> start_rx_queue()` (lines 277-309)

- Line 287: Allocates mempool (min 4096 entries, ≥ `NUM_RX_QUEUE_ENTRIES + NUM_TX_QUEUE_ENTRIES`)
- Lines 291-301: Pre-fills all Rx descriptors with buffers via `pkt_buf_alloc()` (line 293),
  writing physical addresses at line 297

---

## 3. The Polling Loop & Concurrency

### 3.1 Core Rx Polling Loop

**Function:** `[driver/ixgbe.c] -> ixgbe_rx_batch()` (line 656)

```c
uint32_t ixgbe_rx_batch(struct ixy_device* ixy, uint16_t queue_id,
                        struct pkt_buf* bufs[], uint32_t num_bufs)
```

**Rx Queue State:** `[driver/ixgbe.c] -> struct ixgbe_rx_queue` (lines 35-43)

```c
struct ixgbe_rx_queue {
    volatile union ixgbe_adv_rx_desc* descriptors;  // volatile! NIC writes here via DMA
    struct mempool* mempool;
    uint16_t num_entries;
    uint16_t rx_index;                               // current read position
    void* virtual_addresses[];                        // per-desc buffer backpointers
};
```

**DD bit polling** (the fundamental operation — lines 676-678):
```c
volatile union ixgbe_adv_rx_desc* desc_ptr = queue->descriptors + rx_index;
uint32_t status = desc_ptr->wb.upper.status_error;
if (status & IXGBE_RXDADV_STAT_DD) {    // IXGBE_RXD_STAT_DD = 0x01
```

The `volatile` qualifier forces the compiler to re-read `status_error` from memory
each iteration — the NIC writes this field via DMA, so cached register values would
be stale.

**EOP check** (line 679-681): Rejects multi-segment packets with `error()`.
`IXGBE_RXDADV_STAT_EOP` = 0x02.

**Batch loop structure** (line 674):
```c
for (buf_index = 0; buf_index < num_bufs; buf_index++) {
    // ... check DD, read descriptor, swap buffer, advance index ...
    // break on line 704 if DD=0 (no more completed packets)
}
```

The batch size is caller-determined: forward app uses 32, pktgen uses 64.

**Descriptor copy** (line 683): `union ixgbe_adv_rx_desc desc = *desc_ptr` —
full struct copy from volatile pointer, capturing the writeback data locally.

**Ring wrap macro** (line 650):
```c
#define wrap_ring(index, ring_size) (uint16_t)((index + 1) & (ring_size - 1))
```
Power-of-two masking. Ring sizes enforced as power-of-two at line 288.

**Rx tail update** (lines 707-713):
```c
if (rx_index != last_rx_index) {
    set_reg32(dev->addr, IXGBE_RDT(queue_id), last_rx_index);
    queue->rx_index = rx_index;
}
```
- Tail set to `last_rx_index` (last received), NOT `rx_index` (one ahead)
- Setting RDT=RDH would signal "queue full" to NIC — off-by-one is intentional
- Single MMIO write after processing entire batch

### 3.2 Core Tx Polling Loop

**Function:** `[driver/ixgbe.c] -> ixgbe_tx_batch()` (line 743)

**Tx Queue State:** `[driver/ixgbe.c] -> struct ixgbe_tx_queue` (lines 46-55)

```c
struct ixgbe_tx_queue {
    volatile union ixgbe_adv_tx_desc* descriptors;  // volatile!
    uint16_t num_entries;
    uint16_t clean_index;                            // next desc to reclaim
    uint16_t tx_index;                               // next desc to write
    void* virtual_addresses[];                        // buf backpointers
};
```

**Step 1: Tx Cleanup** (lines 756-791)

```c
while (true) {
    int32_t cleanable = queue->tx_index - clean_index;    // line 758
    if (cleanable < 0) cleanable += queue->num_entries;   // handle wrap
    if (cleanable < TX_CLEAN_BATCH) break;                // TX_CLEAN_BATCH = 32 (line 30)

    // Check DD on LAST descriptor of the batch (line 771-774):
    volatile union ixgbe_adv_tx_desc* txd =
        queue->descriptors + cleanup_to;
    if (txd->wb.status & IXGBE_ADVTXD_STAT_DD) {         // DD = 0x01
        // Free all buffers in the batch (lines 775-783):
        while (...) { pkt_buf_free(buf); }
    }
}
```

**Key insight:** DD is checked only on the last descriptor of each 32-descriptor batch.
Since RS is set on every descriptor (see below), if the last one is done, all prior ones
in the batch are guaranteed complete.

**Step 2: Descriptor Write** (lines 796-816)

```c
txd->read.buffer_addr = buf->buf_addr_phy + offsetof(struct pkt_buf, data);  // line 808

txd->read.cmd_type_len =
    IXGBE_ADVTXD_DCMD_EOP  |    // 0x01000000 — End of Packet
    IXGBE_ADVTXD_DCMD_RS   |    // 0x08000000 — Report Status (triggers DD)
    IXGBE_ADVTXD_DCMD_IFCS |    // 0x02000000 — Insert FCS (CRC offload)
    IXGBE_ADVTXD_DCMD_DEXT |    // 0x20000000 — Advanced descriptor format
    IXGBE_ADVTXD_DTYP_DATA |    // 0x00300000 — Data descriptor type
    buf->size;                   // lines 810-811

txd->read.olinfo_status =
    buf->size << IXGBE_ADVTXD_PAYLEN_SHIFT;  // PAYLEN_SHIFT = 14 (line 816)
```

**Full ring detection** (line 799):
```c
if (clean_index == next_index) break;  // ring full, one slot always empty as sentinel
```

**Tx doorbell** (line 820):
```c
set_reg32(dev->addr, IXGBE_TDT(queue_id), queue->tx_index);
```
- Single MMIO write after all descriptors in the batch are written
- Comment at lines 818-819: *"this seems like a textbook case for a release memory order,
  but Intel's driver doesn't even use a compiler barrier here"*
- However, `set_reg32` includes a compiler barrier via `__asm__ volatile`

### 3.3 Memory Barriers and Fences

IXY uses **compiler barriers only** — no CPU memory fences (`sfence`/`lfence`/`mfence`).

**Every compiler barrier instance:**

| Location | Line | Context |
|---|---|---|
| `device.h` | 101 | `set_reg32()` — before MMIO write |
| `device.h` | 106 | `get_reg32()` — before MMIO read |
| `device.h` | 119 | `wait_clear_reg32()` — before first poll |
| `device.h` | 124 | `wait_clear_reg32()` — inside poll loop |
| `device.h` | 129 | `wait_set_reg32()` — before first poll |
| `device.h` | 134 | `wait_set_reg32()` — inside poll loop |
| `device.h` | 143 | `write_io32()` — after pwrite |
| `device.h` | 149, 155 | `write_io16/8()` — after pwrite |
| `device.h` | 159, 167, 175 | `read_io32/16/8()` — before pread |

**Why no CPU fences on x86?**
1. Stores are not reordered with other stores (store-store ordering)
2. Loads are not reordered with other loads (load-load ordering)
3. MMIO writes to uncacheable (UC) memory are serializing w.r.t. prior stores
4. Therefore: descriptor writes (to WB/WC DMA memory) followed by an MMIO store
   to the tail register is inherently ordered by the x86 memory model
5. The compiler barrier prevents only the *compiler* from reordering

**`volatile` on descriptor pointers** (the other half of the ordering story):

| Location | Line | Description |
|---|---|---|
| `ixgbe.c` | 36 | `volatile union ixgbe_adv_rx_desc* descriptors` — Rx queue |
| `ixgbe.c` | 47 | `volatile union ixgbe_adv_tx_desc* descriptors` — Tx queue |
| `ixgbe.c` | 676 | `volatile ... desc_ptr` — Rx hot path |
| `ixgbe.c` | 771, 805 | `volatile ... txd` — Tx cleanup and send |
| `device.h` | 102, 107 | `volatile uint32_t*` — MMIO register access |

**The virtio driver** (`[driver/virtio.c]`) uses `_mm_mfence()` at lines 113, 161, 163,
166, 170, 299, 366, 417, 419, 429, 441, 476, 478 — because virtio's shared memory
region may not be UC-mapped, requiring explicit CPU fences.

**For Rust:** Use `core::ptr::write_volatile` / `core::ptr::read_volatile` for descriptor
access. Use `core::sync::atomic::compiler_fence(Ordering::SeqCst)` before MMIO writes.
For cross-architecture portability, consider `fence(Ordering::Release)` before tail writes
and `fence(Ordering::Acquire)` before reading descriptor status.

### 3.4 Cache Optimizations

#### Explicit Prefetch

**None.** IXY does not use `__builtin_prefetch` or `_mm_prefetch`. This is deliberate —
IXY prioritizes simplicity over maximum throughput. For a production E810 driver, add
prefetch hints for the next batch of descriptors and packet headers.

#### Structural Cache Optimization

| Technique | Location | Details |
|---|---|---|
| Separate cache lines for metadata vs data | `[memory.h:16-27]` | `pkt_buf` header = 64B (CL1), `data[]` starts at offset 64 (CL2) |
| `data[]` aligned to 64 bytes | `[memory.h:23]` | `__attribute__((aligned(64)))` |
| 2MB hugepages | `[memory.c:48]` | Reduces TLB pressure; 1024 entries per hugepage |
| Locked pages | `[memory.c:77]` | `mlock()` prevents swap |
| Batched Tx cleanup | `[driver/ixgbe.c:30]` | `TX_CLEAN_BATCH = 32` — amortizes DD check cost |
| Power-of-two ring sizes | `[driver/ixgbe.c:288]` | Enables bitmask wrap instead of modulo |
| Pre-computed MMIO pointers | (kernel ice driver) | `ring->tail` avoids offset calc on hot path |

**Descriptor sizing:** Each Rx/Tx descriptor is 16 bytes → 4 descriptors per 64-byte
cache line. A batch of 32 descriptors spans 8 cache lines.

#### Tx Writeback Thresholds

`[driver/ixgbe.c:417-423]` — tuned with DPDK defaults:
- pthresh = 36, hthresh = 8, wthresh = 4
- These control when the NIC writes back head pointer updates, reducing PCIe traffic

### 3.5 Application Polling Pattern

#### Forwarding: `[app/ixy-fwd.c]`

**Main loop** (lines 45-65):
```c
while (true) {                                           // infinite busy poll
    forward(dev1, 0, dev2, 0);                           // Rx dev1 → Tx dev2
    forward(dev2, 0, dev1, 0);                           // Rx dev2 → Tx dev1
    if ((counter++ & 0xFFF) == 0) {                      // stats every 4096 iterations
        if (time - last_stats_printed > 1e9) {           // print every ~1 second
            ixy_read_stats(dev1, &stats1);
            print_stats_diff(&stats1, &stats1_old, ...);
            // ...
        }
    }
}
```

**Forward function** (lines 9-24):
```c
struct pkt_buf* bufs[BATCH_SIZE];                         // BATCH_SIZE = 32
uint32_t num_rx = ixy_rx_batch(rx_dev, rx_queue, bufs, BATCH_SIZE);
if (num_rx > 0) {
    for (uint32_t i = 0; i < num_rx; i++)
        bufs[i]->data[1]++;                               // touch packet (realistic workload)
    uint32_t num_tx = ixy_tx_batch(tx_dev, tx_queue, bufs, num_rx);
    for (uint32_t i = num_tx; i < num_rx; i++)
        pkt_buf_free(bufs[i]);                             // drop unsent packets
}
```

**Key decisions:**
- **Drop-on-fail, not busy-wait** — unsent packets freed immediately (line 20-22),
  preventing latency buildup under congestion
- **Packet touch** (line 15) — `bufs[i]->data[1]++` forces L1/L2 cache load, making
  benchmarks realistic (otherwise packets stay in L3 and throughput is unrealistically high)

#### Packet Generator: `[app/ixy-pktgen.c]`

**Main loop** (lines 87-110):
```c
while (true) {
    pkt_buf_alloc_batch(mempool, bufs, BATCH_SIZE);       // BATCH_SIZE = 64
    for (uint32_t i = 0; i < BATCH_SIZE; i++)
        *(uint32_t*)(bufs[i]->data + PKT_SIZE - 4) = seq_num++;  // stamp sequence
    ixy_tx_batch_busy_wait(dev, 0, bufs, BATCH_SIZE);     // busy-wait until all sent
    // ... stats check every 4096 iterations ...
}
```

**`ixy_tx_batch_busy_wait()`** at `[driver/device.h:87-92]`:
```c
static inline void ixy_tx_batch_busy_wait(struct ixy_device* dev, ...) {
    while (num_bufs > 0) {
        uint32_t sent = dev->tx_batch(dev, queue_id, bufs, num_bufs);
        bufs += sent; num_bufs -= sent;
    }
}
```
Loops calling `tx_batch` until all packets are queued — back-pressures on full ring.

#### Stats Without Hot Path Impact

- Counter incremented every iteration (`counter++`)
- Time checked only every 4096 iterations: `(counter++ & 0xFFF) == 0` (`[ixy-fwd.c:50]`)
- Same technique inside `ixgbe_rx_batch` for interrupt checking: `(interrupt->instr_counter++ & 0xFFF) == 0` (`[ixgbe.c:718]`)
- `monotonic_time()` uses `clock_gettime(CLOCK_MONOTONIC)` (`[stats.c:35-38]`) via vDSO — fast but still avoided per-packet
- NIC stats read from MMIO registers only once/second (`[ixgbe.c:635-647]`)
- Comment in `[ixy-pktgen.c:98]`: *"don't check time for every packet, this yields +10% performance :)"*

#### No Rate Limiting / Sleep

Pure busy-poll. No `sleep`, `nanosleep`, `pause`, `yield`, or blocking calls in the
hot path. The only sleep is `usleep(10000)` in init-time `wait_for_link()` (`[ixgbe.c:439]`).

### 3.6 Interrupt Handling (Hybrid Model)

IXY supports a hybrid interrupt/polling model — not typical for production userspace
drivers, but instructive.

**Infrastructure:**
- `[interrupts.h:1-40]` — `struct interrupts`, `struct interrupt_queues`, `struct interrupt_moving_avg`
- `[interrupts.c:1-46]` — `check_interrupt()` dynamic switching logic

**Dynamic switch logic** inside `ixgbe_rx_batch()` (lines 715-734):
```c
if (interrupts_enabled) {
    interrupt->rx_pkts += buf_index;
    if ((interrupt->instr_counter++ & 0xFFF) == 0) {
        // check_interrupt() at interrupts.c:27-46:
        // - Moving average of packets/ms over 5 samples
        // - If avg > 1200 pkts/ms → DISABLE interrupts (switch to polling)
        // - If batch was full → DISABLE interrupts (high load)
        // - Otherwise → ENABLE interrupts (low load, save CPU)
    }
}
```

**Interrupt wait** (blocking receive, `[ixgbe.c:666-668]`):
```c
if (interrupts_enabled && interrupt->interrupt_enabled) {
    vfio_epoll_wait(interrupt->vfio_epoll_fd, 10, dev->ixy.interrupts.timeout_ms);
}
```

**Pure polling mode:** Set `interrupt_timeout = 0` in `ixy_init()` (`[ixgbe.c:551]`).
The pktgen app uses pure polling: `ixy_init(argv[1], 1, 1, 0)` (`[ixy-pktgen.c:73]`).

**For your E810 driver:** Use pure polling mode for peak throughput. VFIO exposes
interrupt eventfds if you need them later for power-management or mixed workloads.

### 3.7 Concurrency Model

**IXY is explicitly single-threaded per queue.**

Evidence:
1. **Mempool not thread-safe** (`[memory.c:88-90]`): plain `uint32_t` stack with no
   locking or atomics
2. **No locks in data path** — no `pthread_mutex`, spinlock, or atomic operations
3. **Queue state is single-writer** — `rx_index`, `tx_index`, `clean_index` are
   plain `uint16_t` fields

**Single-Producer/Single-Consumer queues:**
Each descriptor ring is:
- **Single producer (software):** one thread writes descriptors and advances tail
- **Single consumer (hardware/NIC):** NIC reads descriptors from head to tail
- No multi-thread sharing of a single queue

**No lock-free data structures** (despite the comment at `[memory.h:36]` suggesting
a lock-free stack would add thread safety). The existing stack is O(1) but not concurrent.

**For your E810 driver:** The recommended concurrency model is one thread per queue pair
(Rx + Tx). Each thread owns its mempool, ring buffers, and MMIO tail pointer. No
synchronization needed between queues. This matches DPDK's `lcore` model.

---

## Appendix A: File-Level Architecture Map

```
src/
├── libixy-vfio.c/h     VFIO container/group/device management, DMA mapping, BAR mmap
├── pci.c/h              Sysfs PCI config access, driver unbind, bus master enable
├── memory.c/h           Hugepage alloc, virt-to-phys, mempool, pkt_buf alloc/free
├── interrupts.c/h       Hybrid interrupt/polling threshold logic
├── stats.c/h            monotonic_time(), device_stats, print helpers
├── log.h                check_err() macro, error/info/debug logging
├── driver/
│   ├── device.c/h       Factory function, base ixy_device struct, register access macros
│   ├── ixgbe.c/h        Intel 82599 driver: init, reset, Rx/Tx batch, stats
│   ├── ixgbe_type.h     82599 register offsets, descriptor structs, flag defines
│   ├── virtio.c/h       Virtio-net driver
│   └── virtio_type.h    Virtio register/descriptor types
└── app/
    ├── ixy-fwd.c        L2 forwarding between two ports
    ├── ixy-pktgen.c     Packet generator (Tx-only)
    └── ixy-pcap.c       Packet capture to pcap file
```

## Appendix B: Mapping IXY Patterns to E810 Userspace Driver

| IXY Pattern | E810 Adaptation | Notes |
|---|---|---|
| `set_reg32` / `get_reg32` | Same — MMIO to BAR0 | Register offsets change (see ICE.md §4) |
| Direct descriptor ring DMA | Same — hugepage-backed rings | Ring size, descriptor format differ |
| DD bit polling (Rx/Tx) | Same concept, different bit position | ICE uses flex descriptor `status_error0` bit 0 |
| Mempool with stack free list | Same or lock-free variant | Per-queue pool recommended |
| `pkt_buf` with 64B header | Same layout works | Adjust headroom if needed |
| Single MMIO tail write per batch | Same — `QTX_COMM_DBELL` / `QRX_TAIL` | Rx tail: round to 8-desc boundary |
| No Admin Queue | **Must add Admin Queue** | ICE requires AQ for init, Tx queue enable, RSS, link config |
| Direct register init | **Hybrid** | Rx context: direct registers. Tx context: AQ command |
| VFIO DMA identity mapping | Same — IOVA = vaddr | Works identically for E810 |
| Pure busy-poll loop | Same for peak throughput | Consider VFIO eventfd for AQ completions |

## Appendix C: Critical Constants

| Constant | Value | Location | Purpose |
|---|---|---|---|
| `HUGE_PAGE_BITS` | 21 | memory.h:12 | 2MB hugepage |
| `HUGE_PAGE_SIZE` | 2097152 | memory.h:13 | 2MB |
| `SIZE_PKT_BUF_HEADROOM` | 40 | memory.h:14 | Headroom bytes before data |
| `sizeof(pkt_buf)` | 64 | memory.h:26 | One cache line |
| `offsetof(pkt_buf, data)` | 64 | memory.h:27 | Data starts at CL2 |
| `NUM_RX_QUEUE_ENTRIES` | 512 | ixgbe.c:24 | Rx ring size |
| `NUM_TX_QUEUE_ENTRIES` | 512 | ixgbe.c:25 | Tx ring size |
| `TX_CLEAN_BATCH` | 32 | ixgbe.c:30 | Tx cleanup granularity |
| `BATCH_SIZE` (fwd) | 32 | ixy-fwd.c:7 | Rx/Tx batch size |
| `BATCH_SIZE` (pktgen) | 64 | ixy-pktgen.c:9 | Tx batch size |
| `MIN_DMA_MEMORY` | 4096 | libixy-vfio.c:25 | Min VFIO DMA map size |
| `INTERRUPT_THRESHOLD` | 1200 | interrupts.h:10 | pkts/ms for interrupt disable |
| `MOVING_AVERAGE_RANGE` | 5 | interrupts.h:9 | Interrupt rate averaging window |
