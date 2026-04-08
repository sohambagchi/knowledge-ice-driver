# ICE Driver — Hardware Protocol Map

> Comprehensive index into the Linux upstream `ice` driver for the Intel E810 NIC.
> All paths are relative to `code_refs/ice/` unless otherwise noted.
> The AQ descriptor and shared types live in the kernel's `libie` header at
> `include/linux/net/intel/libie/adminq.h` (included via `ice_adminq_cmd.h:7`).

---

## Table of Contents

1. [Admin Queue (AQ) & Command Structures](#1-admin-queue-aq--command-structures)
2. [Device Initialization Sequence](#2-device-initialization-sequence)
3. [Data Path Configuration (Tx/Rx)](#3-data-path-configuration-txrx)
4. [Hardware Registers (CSRs)](#4-hardware-registers-csrs)

---

## 1. Admin Queue (AQ) & Command Structures

The Admin Queue is the primary firmware control plane. Every non-data-path operation
(link config, VSI management, queue enable/disable, NVM access, RSS, etc.) goes through
AQ command descriptors.

### 1.1 AQ Descriptor Format

**Definition:** `libie/adminq.h` -> `struct libie_aq_desc` (lines 331-348)

```
 Offset  Field           Type      Size   Notes
 ──────  ──────────────  ────────  ────   ─────────────────────────────────
 0x00    flags           __le16    2B     Command/completion flags (see §1.5)
 0x02    opcode          __le16    2B     AQ opcode
 0x04    datalen         __le16    2B     External buffer length
 0x06    retval          __le16    2B     FW return code on completion
 0x08    cookie_high     __le32    4B     Opaque, returned unchanged
 0x0C    cookie_low      __le32    4B     Opaque, returned unchanged
 0x10    params          union     16B    Command-specific payload (see below)
```

**Total size: 32 bytes.** All multi-byte fields are little-endian.
The ring is indexed via `ICE_CTL_Q_DESC(ring, i)` at `[ice_controlq.h:14-15]`.

The `params` union contains these inline members (each 16 bytes):

| Union Member | Struct | File | Purpose |
|---|---|---|---|
| `raw` | `u8[16]` | — | Raw byte access to params |
| `generic` | `libie_aqc_generic` | `libie/adminq.h:21` | addr_high/addr_low for indirect buffers |
| `get_ver` | `libie_aqc_get_ver` | `libie/adminq.h:42` | FW/API version response |
| `driver_ver` | `libie_aqc_driver_ver` | `libie/adminq.h:67` | Driver version notification |
| `res_owner` | `libie_aqc_req_res` | `libie/adminq.h:114` | Resource request/release |
| `get_cap` | `libie_aqc_list_caps` | `libie/adminq.h:138` | Capability query |
| `fw_log` | `libie_aqc_fw_log` | `libie/adminq.h:286` | FW logging config |

**Userspace note:** The `generic` member is the most common — it carries `addr_high`/`addr_low`
(the split 64-bit DMA address of an external data buffer) plus two `__le32` parameter words.
For indirect commands, you fill `params.generic.addr_high/addr_low` with the physical address of
your DMA data buffer.

### 1.2 AQ Opcodes

**Primary definition:** `[ice_adminq_cmd.h] -> enum ice_adminq_opc` (lines 2516-2685)
**Shared opcodes:** `libie/adminq.h -> enum libie_adminq_opc` (lines 227-233)

#### 1.2.1 Device Initialization & Version

| Opcode Define | Hex | Payload Struct | Notes |
|---|---|---|---|
| `libie_adminq_opc_GET_VER` | `0x0001` | `libie_aqc_get_ver` | First AQ command; returns FW/API version |
| `libie_adminq_opc_SEND_DRIVER_VER` | `0x0002` | `libie_aqc_driver_ver` | Tells FW the driver version |
| `ice_adminq_opc_Q_SHUTDOWN` | `0x0003` | `ice_aqc_q_shutdown` | Shutdown AQ on driver unload |
| `ice_adminq_opc_CLEAR_PXE_MODE` | `0x0110` | `ice_aqc_pxe` | Clear PXE boot mode |

#### 1.2.2 Resource Management

| Opcode Define | Hex | Payload Struct | Notes |
|---|---|---|---|
| `libie_adminq_opc_REQ_RES` | `0x0008` | `libie_aqc_req_res` | Acquire global/port resource lock |
| `libie_adminq_opc_REL_RES` | `0x0009` | `libie_aqc_req_res` | Release resource lock |
| `ice_adminq_opc_ALLOC_RES` | `0x0020` | `ice_aqc_alloc_free_res_elem` | Allocate switch/counter resources |
| `ice_adminq_opc_FREE_RES` | `0x0021` | `ice_aqc_alloc_free_res_elem` | Free resources |

#### 1.2.3 Capabilities

| Opcode Define | Hex | Payload Struct | Notes |
|---|---|---|---|
| `libie_adminq_opc_LIST_DEV_CAPS` | `0x000A` | `libie_aqc_list_caps` / `libie_aqc_list_caps_elem` | Query device-wide capabilities |
| `libie_adminq_opc_LIST_FUNC_CAPS` | `0x000B` | `libie_aqc_list_caps` / `libie_aqc_list_caps_elem` | Query per-PF capabilities |

Each capability element is 32 bytes (`libie_aqc_list_caps_elem` at `libie/adminq.h:213`).
Critical capabilities parsed in `[ice_common.c] -> ice_parse_common_caps()`:
VSI count, RSS table size, Rx queue count, Tx queue count, MSIX vectors, max MTU.

#### 1.2.4 MAC Address Management

| Opcode Define | Hex | Payload Struct | Notes |
|---|---|---|---|
| `ice_adminq_opc_MANAGE_MAC_READ` | `0x0107` | `ice_aqc_manage_mac_read` | Read factory/active MAC from NVM |
| `ice_adminq_opc_MANAGE_MAC_WRITE` | `0x0108` | `ice_aqc_manage_mac_write` | Write LAA MAC address |

#### 1.2.5 VSI Management

| Opcode Define | Hex | Payload Struct | Notes |
|---|---|---|---|
| `ice_adminq_opc_ADD_VSI` | `0x0210` | `ice_aqc_add_get_update_free_vsi` / `ice_aqc_vsi_props` | Create VSI; returns VSI number |
| `ice_adminq_opc_UPDATE_VSI` | `0x0211` | same | Modify VSI properties (VLAN, security, RSS) |
| `ice_adminq_opc_GET_VSI_PARAMS` | `0x0212` | same | Read current VSI config |
| `ice_adminq_opc_FREE_VSI` | `0x0213` | same | Destroy VSI |

The `ice_aqc_vsi_props` buffer (~96B, line 159) contains queue mapping, VLAN config,
RSS hash type, and security settings. This is the central configuration blob for a VSI.

#### 1.2.6 Switch / Filter Rules

| Opcode Define | Hex | Payload Struct | Notes |
|---|---|---|---|
| `ice_adminq_opc_GET_SW_CFG` | `0x0200` | `ice_aqc_get_sw_cfg` | Query switch topology |
| `ice_adminq_opc_ADD_SW_RULES` | `0x02A0` | `ice_sw_rule_*` variants | Add MAC/VLAN filter rules |
| `ice_adminq_opc_UPDATE_SW_RULES` | `0x02A1` | same | Update existing rules |
| `ice_adminq_opc_REMOVE_SW_RULES` | `0x02A2` | same | Remove rules |

#### 1.2.7 PHY / Link Status

| Opcode Define | Hex | Payload Struct | Notes |
|---|---|---|---|
| `ice_adminq_opc_GET_PHY_CAPS` | `0x0600` | `ice_aqc_get_phy_caps` / `ice_aqc_get_phy_caps_data` | Query PHY abilities |
| `ice_adminq_opc_SET_PHY_CFG` | `0x0601` | `ice_aqc_set_phy_cfg_data` | Configure link speed/FEC |
| `ice_adminq_opc_RESTART_AN` | `0x0605` | `ice_aqc_restart_an` | Restart auto-negotiation |
| `ice_adminq_opc_GET_LINK_STATUS` | `0x0607` | `ice_aqc_get_link_status_data` | Poll link state |
| `ice_adminq_opc_SET_EVENT_MASK` | `0x0613` | `ice_aqc_set_event_mask` | Enable/disable async link events |

#### 1.2.8 Tx Queue Management (via AQ)

| Opcode Define | Hex | Payload Struct | Notes |
|---|---|---|---|
| `ice_adminq_opc_ADD_TXQS` | `0x0C30` | `ice_aqc_add_txqs` / `ice_aqc_add_tx_qgrp` | Enable Tx queues + program Tx context |
| `ice_adminq_opc_DIS_TXQS` | `0x0C31` | `ice_aqc_dis_txqs` / `ice_aqc_dis_txq_item` | Disable Tx queues |
| `ice_adminq_opc_CFG_TXQS` | `0x0C32` | `ice_aqc_cfg_txqs` / `ice_aqc_cfg_txq_item` | Reconfigure Tx queues |

**Critical:** Tx queue context is programmed via AQ (not direct register writes). Rx context
uses direct register writes to `QRX_CONTEXT`. This asymmetry is important for userspace.

#### 1.2.9 RSS Configuration

| Opcode Define | Hex | Payload Struct | Notes |
|---|---|---|---|
| `ice_adminq_opc_SET_RSS_KEY` | `0x0B02` | `ice_aqc_get_set_rss_keys` | Program Toeplitz hash key |
| `ice_adminq_opc_GET_RSS_KEY` | `0x0B04` | same | Read current hash key |
| `ice_adminq_opc_SET_RSS_LUT` | `0x0B03` | `ice_aqc_get_set_rss_lut` | Program indirection table |
| `ice_adminq_opc_GET_RSS_LUT` | `0x0B05` | same | Read indirection table |

#### 1.2.10 Scheduler Topology

| Opcode Define | Hex | Notes |
|---|---|---|
| `ice_adminq_opc_GET_DFLT_TOPO` | `0x0400` | Query default Tx scheduler tree |
| `ice_adminq_opc_ADD_SCHED_ELEMS` | `0x0401` | Add scheduler nodes (required for Tx queues) |
| `ice_adminq_opc_DELETE_SCHED_ELEMS` | `0x040F` | Remove scheduler nodes |

#### 1.2.11 NVM Access

| Opcode Define | Hex | Notes |
|---|---|---|
| `ice_adminq_opc_NVM_READ` | `0x0701` | Read NVM flash sections |
| `ice_adminq_opc_NVM_WRITE` | `0x0702` | Write NVM (firmware update) |
| `ice_adminq_opc_NVM_CHECKSUM` | `0x0706` | Verify NVM checksum |

#### 1.2.12 DDP (Dynamic Device Personalization)

| Opcode Define | Hex | Notes |
|---|---|---|
| `ice_adminq_opc_DOWNLOAD_PKG` | `0x0C40` | Load DDP package into firmware |
| `ice_adminq_opc_GET_PKG_INFO_LIST` | `0x0C43` | List loaded packages |

### 1.3 Critical Payload Structs (Detailed)

#### `ice_aqc_manage_mac_read` — `[ice_adminq_cmd.h:27]`

```c
struct ice_aqc_manage_mac_read {
    __le16 flags;          // ICE_AQC_MAN_MAC_LAN_ADDR_TYPE=0x0040
    u8     rsvd[6];
    __le32 addr_high;      // DMA buffer address (high 32 bits)
    __le32 addr_low;       // DMA buffer address (low 32 bits)
};
```

Response elements in external buffer: `ice_aqc_manage_mac_read_resp` (line 41):
`lport_num` (u8), `addr_type` (u8), `mac_addr[ETH_ALEN]` (6 bytes).

#### `ice_aqc_add_get_update_free_vsi` — `[ice_adminq_cmd.h:134]`

```c
struct ice_aqc_add_get_update_free_vsi {
    __le16 vsi_num;       // bits [9:0] = VSI number, [13:10] = function
    u8     cmd_flags;
    u8     vf_id;
    __le16 vsi_flags;
    __le16 act_q_pairs;   // active queue pairs
    __le32 addr_high;
    __le32 addr_low;      // -> ice_aqc_vsi_props buffer (~96B)
};
```

The `ice_aqc_vsi_props` buffer (line 159) contains the complete VSI configuration:
queue maps, VLAN settings, RSS hash function select (`q_opt_rss`), security flags.

#### `ice_aqc_add_tx_qgrp` — `[ice_adminq_cmd.h:2207]`

```c
struct ice_aqc_add_tx_qgrp {
    __le32 parent_teid;    // parent scheduler node TEID
    u8     num_txqs;
    u8     rsvd[3];
    struct ice_aqc_add_txqs_perq txqs[];  // per-queue context + ring info
};
```

Each `ice_aqc_add_txqs_perq` (line 2194) contains:
- `txq_id` (__le16) — queue index
- `flags` (u8)
- `q_teid` (__le32) — assigned TEID (output)
- `txq_ctx` — the packed Tx queue context bytes

#### `ice_aqc_get_phy_caps_data` — `[ice_adminq_cmd.h:308]`

Large struct (~100+ bytes) containing:
- `phy_type_low` (__le64), `phy_type_high` (__le64) — supported PHY types
- `caps` (u8) — capabilities flags (AN, pause, low-power)
- `link_fec_options` (u8) — FEC mode support
- Many speed/module/media fields

#### `ice_aqc_get_link_status_data` — `[ice_adminq_cmd.h:426]`

Key fields: `link_info` (u8, bit 0 = `ICE_AQ_LINK_UP`), `link_speed` (__le16),
`an_info` (u8), `ext_info` (u8), `phy_type_low/high` (__le64).

#### `libie_aqc_list_caps_elem` — `[libie/adminq.h:213]`

```c
struct libie_aqc_list_caps_elem {
    __le16 cap;           // capability ID
    u8     major_ver;
    u8     minor_ver;
    __le32 number;        // capability count/value
    __le32 logical_id;
    __le32 phys_id;
    __le64 rsvd1;
    __le64 rsvd2;
};  // 32 bytes total
```

### 1.4 AQ Return Codes & Error Handling

**Definition:** `libie/adminq.h -> enum libie_aq_err` (lines 370-390)

| Constant | Value | Meaning |
|---|---|---|
| `LIBIE_AQ_RC_OK` | 0 | Success |
| `LIBIE_AQ_RC_EPERM` | 1 | Permission denied |
| `LIBIE_AQ_RC_ENOENT` | 2 | No such element |
| `LIBIE_AQ_RC_ESRCH` | 3 | Bad opcode |
| `LIBIE_AQ_RC_EINTR` | 4 | Interrupted |
| `LIBIE_AQ_RC_EIO` | 5 | I/O error |
| `LIBIE_AQ_RC_ENXIO` | 6 | No such resource |
| `LIBIE_AQ_RC_E2BIG` | 7 | Arg too long |
| `LIBIE_AQ_RC_EAGAIN` | 8 | Try again |
| `LIBIE_AQ_RC_ENOMEM` | 9 | Out of memory |
| `LIBIE_AQ_RC_EACCES` | 10 | Permission denied |
| `LIBIE_AQ_RC_EFAULT` | 11 | Bad address |
| `LIBIE_AQ_RC_EBUSY` | 12 | Device busy (triggers retry) |
| `LIBIE_AQ_RC_EEXIST` | 13 | Object exists |
| `LIBIE_AQ_RC_EINVAL` | 14 | Invalid argument |
| `LIBIE_AQ_RC_ENOTTY` | 15 | Not a typewriter |
| `LIBIE_AQ_RC_ENOSPC` | 16 | No space left |
| `LIBIE_AQ_RC_ENOSYS` | 17 | Function not implemented |
| `LIBIE_AQ_RC_EMODE` | 18 | Not allowed in current mode |
| `LIBIE_AQ_RC_EBADBUF` | 28 | Bad buffer |

**Command submission:** `[ice_controlq.c] -> ice_sq_send_cmd()` (line 994)

Error detection flow:
1. After submitting descriptor (writing tail), polls for `LIBIE_AQ_FLAG_DD` in flags (line 1080)
2. On timeout (DD not set): returns `-ETIMEDOUT`, sets `sq_last_status = ICE_AQ_RC_ENOSYS` (line 1085)
3. On completion: reads `retval` from descriptor, masks to `& 0xFF` (line 1113)
4. Non-zero `retval` → returns `-EIO`, stores error code in `cq->sq_last_status`

**Retry wrapper:** `[ice_common.c] -> ice_sq_send_cmd_retry()` (line 1876)
- Retries up to 3 times (`ICE_SQ_SEND_MAX_EXECUTE`)
- Only retries on `LIBIE_AQ_RC_EBUSY`
- 10ms delay between retries (`ICE_SQ_SEND_DELAY_TIME_MS`)

**Global lock wrapper:** `[ice_common.c] -> ice_aq_send_cmd()` (line 1930)
- Acquires `ice_cfg_lock` for serialized AQ access

### 1.5 AQ Descriptor Flags

**Definition:** `libie/adminq.h` (lines 353-367)

| Flag | Value | Bit | Meaning |
|---|---|---|---|
| `LIBIE_AQ_FLAG_DD` | `BIT(0)` | 0 | **Descriptor Done** — HW sets on completion |
| `LIBIE_AQ_FLAG_CMP` | `BIT(1)` | 1 | Command Complete |
| `LIBIE_AQ_FLAG_ERR` | `BIT(2)` | 2 | Error — check `retval` |
| `LIBIE_AQ_FLAG_VFE` | `BIT(3)` | 3 | VF-related error |
| `LIBIE_AQ_FLAG_LB` | `BIT(9)` | 9 | Large Buffer (data > 512B) |
| `LIBIE_AQ_FLAG_RD` | `BIT(10)` | 10 | Read direction — buffer is host→FW |
| `LIBIE_AQ_FLAG_VFC` | `BIT(11)` | 11 | VF control command |
| `LIBIE_AQ_FLAG_BUF` | `BIT(12)` | 12 | External data buffer is present |
| `LIBIE_AQ_FLAG_SI` | `BIT(13)` | 13 | Suppress Interrupt on completion |
| `LIBIE_AQ_FLAG_EI` | `BIT(14)` | 14 | Error Interrupt enable |
| `LIBIE_AQ_FLAG_FE` | `BIT(15)` | 15 | Fatal Error |

**Buffer size constants:**
- `LIBIE_AQ_LG_BUF` = 512 — threshold for setting `LB` flag
- `LIBIE_AQ_MAX_BUF_LEN` = 4096 — maximum AQ data buffer

**Usage in `ice_sq_send_cmd()`:**
- Line 1024: If `buf_size > 0` → sets `BUF` flag
- Line 1026: If `buf_size > 512` → also sets `LB` flag
- Line 1031: If `RD` flag is set → copies host buffer data into DMA region
- Line 1080: Polls `DD` flag for completion

**Default flags:** `[ice_controlq.c] -> ice_fill_dflt_direct_cmd_desc()` (line 1153)
sets `SI` (suppress interrupt) by default on all commands.

### 1.6 AQ Initialization

**Top-level:** `[ice_controlq.c] -> ice_init_all_ctrlq()` (line 745) — initializes
AdminQ, Sideband, and Mailbox control queues.

**Per-queue chain:**

```
ice_init_ctrlq()                    [ice_controlq.c:606]
├── ice_adminq_init_regs()          [ice_controlq.c:34]
│   Sets cq->sq.{head,tail,len,bah,bal} to PF_FW_ATQ* register offsets
│   Sets cq->rq.{head,tail,len,bah,bal} to PF_FW_ARQ* register offsets
├── ice_init_sq()                   [ice_controlq.c:348]
│   ├── ice_alloc_ctrlq_sq_ring()   [ice_controlq.c:90]
│   │   dmam_alloc_coherent() for descriptor ring
│   │   ring_size = num_entries * sizeof(libie_aq_desc) = num_entries * 32
│   ├── ice_alloc_sq_bufs()         [ice_controlq.c:218]
│   │   Allocates per-descriptor DMA data buffers (sq_buf_size each)
│   └── ice_cfg_sq_regs()           [ice_controlq.c:287]
│       Writes: HEAD=0, TAIL=0, BAL=dma_low, BAH=dma_high, LEN=(count|ENABLE)
└── ice_init_rq()                   [ice_controlq.c:408]
    ├── ice_alloc_ctrlq_rq_ring()   [ice_controlq.c:110]
    ├── ice_alloc_rq_bufs()         [ice_controlq.c:146]
    │   Pre-fills each RQ descriptor: flags=BUF(+LB if >512), datalen, addr
    └── ice_cfg_rq_regs()           [ice_controlq.c:299]
        Writes: HEAD=0, TAIL=(count-1), BAL/BAH, LEN=(count|ENABLE)
```

**Register programming order** (from `ice_cfg_sq_regs`, line 287):
1. Write HEAD = 0 (clear head pointer)
2. Write TAIL = 0 (reset tail)
3. Write LEN = `count | ENABLE_M` (set length and enable)
4. Write BAL = low 32 bits of DMA address
5. Write BAH = high 32 bits of DMA address
6. Read back LEN and verify HEAD has been cleared by hardware

**Control queue structs:** `[ice_controlq.h]`
- `struct ice_ctl_q_ring` (line 18) — per-ring state: desc buffer, register offsets,
  `next_to_use`, `next_to_clean`, count
- `struct ice_ctl_q_info` (line 56) — per-queue: sq + rq rings, entry counts, buffer sizes,
  `sq_last_status`, mutexes

---

## 2. Device Initialization Sequence

### 2.1 Probe Entry Point

**Entry:** `[ice_main.c] -> ice_probe()` — PCI probe callback.

Complete linearized initialization sequence (42 steps):

| # | Operation | Key Function | File:Line |
|---|---|---|---|
| 1 | PCI enable + set DMA mask | `pci_enable_device_mem`, `dma_set_mask_and_coherent` | ice_main.c |
| 2 | Map BAR0 | `pcim_iomap_regions` | ice_main.c |
| 3 | Allocate `ice_pf` struct | `ice_allocate_pf` | ice_main.c |
| 4 | Store hw_addr (BAR0 ptr) | `hw->hw_addr = ...` | ice_main.c |
| 5 | Init HW struct | `ice_init_hw()` | ice_common.c |
| 6 | — Detect MAC type | `ice_set_mac_type()` | ice_common.c:1059 |
| 7 | — Set default AQ sizes | 32 entries send, 64 entries receive | ice_common.c |
| 8 | — Create AQ locks | `ice_create_all_ctrlq()` | ice_controlq.c:808 |
| 9 | — Init AQ rings | `ice_init_all_ctrlq()` | ice_controlq.c:745 |
| 10 | — Init check (FW ver) | `ice_init_check_adminq()` | ice_controlq.c:570 |
| 11 | — Get FW version | AQ opcode `0x0001` | ice_common.c |
| 12 | — Verify API version | Check `api_major`/`api_minor` compat | ice_common.c |
| 13 | — Clear PXE mode | AQ opcode `0x0110` | ice_common.c |
| 14 | — Init NVM | `ice_init_nvm()` — detect flash size, read NVM ver | ice_nvm.c |
| 15 | — Query device caps | AQ opcode `0x000A` | ice_common.c |
| 16 | — Query function caps | AQ opcode `0x000B` | ice_common.c |
| 17 | — Get MAC address | AQ opcode `0x0107` | ice_common.c |
| 18 | — Init port info | Store port number, get switch config | ice_common.c |
| 19 | — Get link status | AQ opcode `0x0607` | ice_common.c |
| 20 | — Init scheduler | `ice_sched_init_port()` — query Tx topo | ice_sched.c |
| 21 | — Load DDP package | `ice_init_ddp_config()` | ice_ddp.c |
| 22 | Allocate MSI-X vectors | `ice_init_interrupt_scheme()` | ice_irq.c |
| 23 | Setup PF VSI | `ice_vsi_setup()` | ice_lib.c |
| 24 | — Allocate VSI struct | `ice_vsi_alloc()` | ice_lib.c |
| 25 | — Add VSI via AQ | AQ opcode `0x0210` | ice_lib.c |
| 26 | — Setup Rx/Tx rings | Allocate ring arrays | ice_lib.c |
| 27 | Configure PHY | `ice_configure_phy()` | ice_main.c |
| 28 | — Get PHY caps | AQ opcode `0x0600` | ice_common.c |
| 29 | — Set PHY config | AQ opcode `0x0601` | ice_common.c |
| 30 | — Restart AN | AQ opcode `0x0605` | ice_common.c |
| 31 | Set event mask | AQ opcode `0x0613` | ice_main.c |
| 32 | Register netdev | `register_netdev()` | ice_main.c |

### 2.2 Hardware Reset Sequence

**PF Reset:** `[ice_common.c] -> ice_pf_reset()` (line 1295)

1. Read `PFGEN_CTRL` (0x00091000)
2. Write `PFGEN_CTRL | PFGEN_CTRL_PFSWR_M` (BIT(0)) — triggers PF software reset
3. Poll until `PFGEN_CTRL_PFSWR_M` clears (HW self-clearing bit)

**Reset Status Polling:** `[ice_common.c] -> ice_check_reset()` (line 1235)

1. Poll `GLGEN_RSTAT` (0x000B8188) until `DEVSTATE_M` (bits [1:0]) == 0 (device ready)
2. Poll `GLNVM_ULD` (0x000B6008) until all required NVM-done bits are set
3. Check `GL_MNG_FWSM` (0x000B6134) bit 30 — FW loading complete

**Timing:** The reset path includes multi-second polling timeouts. No fixed delay —
purely status-register polling with backoff.

### 2.3 Firmware Version Negotiation

**Function:** `[ice_controlq.c] -> ice_init_check_adminq()` (line 570)
calls `[ice_common.c] -> ice_aq_get_fw_ver()`

- Sends AQ opcode `0x0001` (`GET_VER`)
- Response in `libie_aqc_get_ver` params: `fw_major`, `fw_minor`, `fw_build`, `api_major`, `api_minor`, `api_patch`
- Driver checks `api_major` == expected (currently 1); `api_minor` >= minimum
- Mismatch: logs warning but continues (soft fail) if major matches; hard fail if major differs

### 2.4 Capability Discovery

**Function:** `[ice_common.c] -> ice_aq_list_caps()` (calls opcode `0x000A`/`0x000B`)

Parsed in `ice_parse_common_caps()` — key capability IDs:
- VSI count, Tx/Rx queue count, MSIX vector count
- RSS table size (LUT entries), max MTU
- DCB support, RDMA, PTP
- Number of ports, speed capabilities

### 2.5 MAC Address Reading

**Function:** `[ice_common.c] -> ice_aq_manage_mac_read()` → AQ opcode `0x0107`

- Sends command with `flags = ICE_AQC_MAN_MAC_LAN_ADDR_TYPE` (0x0040)
- Response buffer contains `ice_aqc_manage_mac_read_resp` entries: `lport_num`, `addr_type`, `mac_addr[6]`
- Driver stores the LAN MAC in `hw->port_info->mac.lan_addr`

### 2.6 Key Data Structures

**`struct ice_hw`** — `[ice_type.h:892]` — Hardware abstraction, holds:
- `hw_addr` (u8 __iomem*) — BAR0 mapped pointer
- `adminq`, `sbq`, `mailboxq` — control queue info structs
- `port_info` — link/port state
- `fw_*` fields — firmware version cache

**`struct ice_pf`** — `[ice.h]` — Per-PF state, holds:
- `hw` — the ice_hw struct
- `vsi[]` — array of VSI pointers
- `irq_tracker` — MSIX vector management
- `state` — bitmask of driver state flags

**`struct ice_vsi`** — `[ice.h]` — Virtual Station Interface:
- `tx_rings[]`, `rx_rings[]` — per-queue ring pointers
- `vsi_num` — HW VSI number from AQ
- `q_vectors[]` — interrupt vector associations

---

## 3. Data Path Configuration (Tx/Rx)

### 3.1 Tx Descriptor Format

**Definition:** `[ice_lan_tx_rx.h] -> struct ice_tx_desc` (lines 425-428)

```
 Offset  Field                  Type     Size  Notes
 ──────  ─────────────────────  ───────  ────  ──────────────
 0x00    buf_addr               __le64   8B    DMA address of packet data
 0x08    cmd_type_offset_bsz    __le64   8B    Packed command/type/offset/size
```

**Total: 16 bytes.** All little-endian.

**`cmd_type_offset_bsz` bit layout** (lines 430-478):

| Bits | Field | Width | Values/Notes |
|---|---|---|---|
| [3:0] | DTYPE | 4 | `DATA=0x0`, `CTX=0x1`, `FLTR_PROG=0x8`, `DESC_DONE=0xF` |
| [15:4] | CMD | 12 | See CMD flags below |
| [33:16] | OFFSET | 18 | MACLEN[6:0], IPLEN[13:7], L4LEN[17:14] |
| [47:34] | TX_BUF_SZ | 14 | Buffer size in bytes |
| [63:48] | L2TAG1 | 16 | VLAN tag (if IL2TAG1 cmd flag set) |

**CMD flags** (`enum ice_tx_desc_cmd_bits`, lines 441-453):

| Flag | Bit | Purpose |
|---|---|---|
| `EOP` | 0 | End of Packet |
| `RS` | 1 | Report Status (triggers DD writeback) |
| `IL2TAG1` | 2 | Insert L2 Tag 1 (VLAN) |
| `DUMMY` | 3 | Dummy descriptor (no data) |
| `IIPT_IPV6` | 5 | Inner IP = IPv6 |
| `IIPT_IPV4` | 6 | Inner IP = IPv4 (no checksum offload) |
| `IIPT_IPV4_CSUM` | 5+6 | Inner IP = IPv4 with checksum offload |
| `L4T_EOFT_TCP` | 8 | L4 = TCP |
| `L4T_EOFT_SCTP` | 9 | L4 = SCTP |
| `L4T_EOFT_UDP` | 8+9 | L4 = UDP |
| `RE` | 11 | Retransmit Enable |

**Helper:** `[ice_txrx_lib.h:46-54] -> ice_build_ctob()` assembles the full `cmd_type_offset_bsz` value.

**Descriptor accessor:** `[ice.h:133] -> ICE_TX_DESC(R, i)` casts ring memory to `ice_tx_desc*`.

### 3.2 Tx Context Descriptor

**Definition:** `[ice_lan_tx_rx.h] -> struct ice_tx_ctx_desc` (lines 481-486)

```
 Offset  Field               Type     Size  Notes
 ──────  ──────────────────  ───────  ────  ──────────────
 0x00    tunneling_params    __le32   4B    Tunnel offload params
 0x04    l2tag2              __le16   2B    Outer VLAN tag
 0x06    gcs                 __le16   2B    Generic checksum
 0x08    qw1                 __le64   8B    Packed: DTYPE=CTX(0x1), CMD, TSO fields
```

**Total: 16 bytes.** Interleaved with data descriptors when tunnel offload, VLAN insertion,
or TSO is needed.

### 3.3 Rx Descriptor Format (Flex)

**Definition:** `[ice_lan_tx_rx.h] -> union ice_32b_rx_flex_desc` (lines 167-209)

The ICE driver always uses **32-byte flex descriptors** (RxDID 2 profile).

**Read format** (software → hardware, pre-fill):
```
 Offset  Field      Type     Size  Notes
 ──────  ─────────  ───────  ────  ──────────────
 0x00    pkt_addr   __le64   8B    DMA address for packet data
 0x08    hdr_addr   __le64   8B    DMA address for header (if split enabled)
 0x10    reserved   —        16B   Zeroed
```

**Writeback format** (hardware → software, on completion):
```
 Offset  Field                      Type     Size  Notes
 ──────  ─────────────────────────  ───────  ────  ──────────────
 0x00    rxdid (6b) + misc          u8       2B    RxDID, mirror, umbcast
 0x02    ptype_flex_flags0          __le16   2B    Packet type (10 bits) + flex flags
 0x04    pkt_len                    __le16   2B    Packet length (14 bits)
 0x06    hdr_len_sph_flags1         __le16   2B    Header length + split flag
 0x08    status_error0              __le16   2B    DD, EOF, checksum status (see below)
 0x0A    l2tag1                     __le16   2B    Inner VLAN tag
 0x0C    rss_hash / flow_id         __le32   4B    RSS hash value (RxDID 2 profile)
 0x10    status_error1              __le16   2B    NAT, L2TAG2P
 0x12    flex_flags2                u8       1B    Additional flex flags
 0x13    time_stamp_low             u8       1B    Timestamp low byte
 0x14    l2tag2_1st                 __le16   2B    First outer VLAN
 0x16    l2tag2_2nd                 __le16   2B    Second outer VLAN
 0x18    flow_id / src_vsi          varies   4B    Profile-dependent
 0x1C    flex_ts / reserved         __le32   4B    Flex timestamp
```

**NIC profile struct:** `[ice_lan_tx_rx.h] -> struct ice_32b_rx_flex_desc_nic` (lines 215-244) —
RxDID 2 profile with `rss_hash` and `raw_csum` fields.

### 3.4 Rx Status/Error Bits

**`status_error0`:** `[ice_lan_tx_rx.h] -> enum ice_rx_flex_desc_status_error_0_bits` (lines 348-367)

| Bit | Name | Purpose |
|---|---|---|
| 0 | DD | **Descriptor Done** — poll this bit |
| 1 | EOF | End of Frame |
| 2 | HBO | Header Buffer Overflow |
| 3 | L3L4P | L3/L4 headers parsed |
| 4 | XSUM_IPE | IP checksum error |
| 5 | XSUM_L4E | L4 checksum error |
| 6 | XSUM_EIPE | Outer IP checksum error (tunnel) |
| 7 | XSUM_EUDPE | Outer UDP checksum error (tunnel) |
| 8 | LPBK | Loopback |
| 9 | IPV6EXADD | IPv6 extension header present (no L4 csum) |
| 10 | RXE | Rx error |
| 11 | CRCP | CRC posted (stripped) |
| 12 | RSS_VALID | RSS hash is valid |
| 13 | L2TAG1P | L2 Tag 1 present |
| 14 | XTRMD0_VALID | Extraction metadata 0 valid |
| 15 | XTRMD1_VALID | Extraction metadata 1 valid |

**`status_error1`:** (lines 369-375)
- Bit 4: `NAT` — NAT detected
- Bit 11: `L2TAG2P` — L2 Tag 2 present

**Key masks:**
- `ICE_RX_FLEX_DESC_PTYPE_M` = `0x3FF` (10 bits, line 340)
- `ICE_RX_FLX_DESC_PKT_LEN_M` = `0x3FFF` (14 bits, line 343)

### 3.5 Ring Structures

**Tx Ring:** `[ice_txrx.h] -> struct ice_tx_ring` (lines 305-343)

Key fields:
- `desc` (void*) — DMA descriptor ring base address (virtual)
- `tx_buf` (struct ice_tx_buf*) — per-descriptor software buffer tracking
- `tail` (u8 __iomem*) — pre-computed MMIO pointer to tail doorbell register
- `next_to_use` (u16) — producer index (software writes here)
- `next_to_clean` (u16) — consumer index (completed descriptors)
- `count` — ring size (number of descriptors)
- `dma` — ring base DMA/physical address
- `q_index`, `reg_idx` — queue identifiers

**Rx Ring:** `[ice_txrx.h] -> struct ice_rx_ring` (lines 238-303)

Same pattern plus:
- `next_to_alloc` — buffer allocation watermark
- `rx_buf_len` — per-buffer DMA length
- `hdr_len` for header split mode

**Available descriptors macro:** `[ice_txrx.h:47-49] -> ICE_DESC_UNUSED(R)`

### 3.6 Queue Context Programming

#### Rx Queue Context (Direct Register Write)

**Struct:** `[ice_lan_tx_rx.h:382-406] -> struct ice_rlan_ctx`

**Bit field layout** (`[ice_common.c:1422-1444] -> ice_rlan_ctx_fields[]`):

| Field | Width | LSB | Purpose |
|---|---|---|---|
| head | 13 | 0 | Initial head pointer |
| cpuid | 8 | 13 | CPU ID for interrupt affinity |
| base | 57 | 32 | Ring base address (8B-aligned, >> 7) |
| qlen | 13 | 89 | Ring length (number of descriptors) |
| dbuf | 7 | 102 | Data buffer size (in 128B units) |
| hbuf | 5 | 109 | Header buffer size (in 64B units) |
| dtype | 2 | 114 | Descriptor type (0=no split, 1=header split) |
| dsize | 1 | 116 | Descriptor size (0=16B, 1=32B) — **must be 1 for flex** |
| crcstrip | 1 | 117 | Strip CRC from packets |
| l2tsel | 1 | 119 | L2 tag selection |
| hsplit_0 | 4 | 120 | Header split mode bits |
| rxmax | 14 | 174 | Max frame size |
| lrxqthresh | 3 | 198 | Low Rx queue threshold |
| prefena | 1 | 201 | Prefetch enable |

**Programming path:**
1. `[ice_base.c:473-605] -> ice_setup_rx_ctx()` — fills `ice_rlan_ctx` struct
2. `[ice_common.c:1487-1499] -> ice_write_rxq_ctx()` — packs and writes via
3. `ice_copy_rxq_ctx_to_hw()` → direct MMIO writes to `QRX_CONTEXT(i, rxq_index)` registers

#### Tx Queue Context (via Admin Queue)

**Struct:** `[ice_lan_tx_rx.h:541-573] -> struct ice_tlan_ctx`

**Bit field layout** (`[ice_common.c:1527-1556] -> ice_tlan_ctx_fields[]`):

| Field | Width | LSB | Purpose |
|---|---|---|---|
| base | 57 | 0 | Ring base address |
| port_num | 3 | 57 | Port number |
| pf_num | 3 | 65 | PF number |
| vmvf_num | 10 | 68 | VM/VF number |
| vmvf_type | 2 | 78 | 0=PF, 1=VF, 2=VMDQ2 |
| src_vsi | 10 | 80 | Source VSI number |
| cpuid | 8 | 94 | CPU ID |
| tphrd_desc | 1 | 103 | TPH read descriptor enable |
| qlen | 13 | 135 | Ring length |
| tso_ena | 1 | 152 | TSO enable |
| legacy_int | 1 | 164 | Legacy interrupt mode |
| drop_ena | 1 | 165 | Drop enable on queue full |

**Programming path:**
1. `[ice_base.c:342-393] -> ice_setup_tx_ctx()` — fills `ice_tlan_ctx` struct
2. `[ice_base.c:1038-1130] -> ice_vsi_cfg_txq()` — packs context via `ice_pack_txq_ctx()`
3. Sends `ADD_TXQS` AQ command (opcode `0x0C30`) via `ice_ena_vsi_txq()`

**Critical asymmetry:** Rx context → direct register writes. Tx context → AQ command.
A userspace driver must implement both paths.

### 3.7 Tail Register / Doorbell Writes

**Tx doorbell** (hot path):
- Setup: `[ice_base.c:1069]` → `tx_ring->tail = hw->hw_addr + QTX_COMM_DBELL(pf_q)`
- Write: `[ice_txrx.c:1558]` → `writel_relaxed(i, tx_ring->tail)` with `wmb()` at line 1508

**Rx refill tail** (hot path):
- Setup: `[ice_base.c:601]` → `ring->tail = hw->hw_addr + QRX_TAIL(pf_q)`
- Write: `[ice_txrx_lib.c:39]` → `writel(val, rx_ring->tail)` with `wmb()` before

**Rx tail coalescing:** `[ice_txrx_lib.c:17-41] -> ice_release_rx_desc()` rounds the tail
down to 8-descriptor boundaries (`val &= ~0x7`). This reduces PCIe MMIO write traffic.

**Memory ordering:** All doorbell writes use `wmb()` (write memory barrier) before the MMIO
write to ensure descriptor data (written to DMA-coherent memory) is visible to the NIC
before the tail pointer advances.

### 3.8 Checksum Offload

#### Tx Checksum: `[ice_txrx.c:1584-1792] -> ice_tx_csum()`

CMD bit encoding in `cmd_type_offset_bsz`:
- IPv4 + TSO: `ICE_TX_DESC_CMD_IIPT_IPV4_CSUM` (0x0060)
- IPv4 no TSO: `ICE_TX_DESC_CMD_IIPT_IPV4` (0x0040)
- IPv6: `ICE_TX_DESC_CMD_IIPT_IPV6` (0x0020)
- TCP: `ICE_TX_DESC_CMD_L4T_EOFT_TCP` (0x0100)
- UDP: `L4T = 0x0300`
- SCTP: `L4T = 0x0200`

OFFSET field packs MACLEN, IPLEN, L4LEN into 18 bits.

#### Rx Checksum: `[ice_txrx_lib.c:110-178] -> ice_rx_csum()`

Reads `status_error0` bits: `L3L4P`, `XSUM_IPE`, `XSUM_L4E`, `XSUM_EIPE`, `XSUM_EUDPE`.
If all checksums pass → sets `CHECKSUM_UNNECESSARY` on the packet.

### 3.9 RSS (Receive Side Scaling)

| Operation | Function | Mechanism |
|---|---|---|
| Set hash key | `[ice_main.c:7930-7943] -> ice_set_rss_key()` | AQ `ice_aq_set_rss_key` |
| Set LUT | `[ice_main.c:7901-7921] -> ice_set_rss_lut()` | AQ `ice_aq_set_rss_lut` |
| Set hash function | `[ice_main.c:8034-8078] -> ice_set_rss_hfunc()` | VSI context update |
| Read hash from Rx | `[ice_txrx_lib.c:49-58] -> ice_get_rx_hash()` | `nic_mdid->rss_hash` field in flex descriptor |

Hash types: `ICE_AQ_VSI_Q_OPT_RSS_HASH_TPLZ` (Toeplitz) or
`ICE_AQ_VSI_Q_OPT_RSS_HASH_SYM_TPLZ` (symmetric Toeplitz), set via VSI context `q_opt_rss`.
RSS hash is read from flex NIC descriptor only when `RSS_VALID` bit is set in `status_error0`.

### 3.10 Tx Completion / Cleanup

**Main cleanup:** `[ice_txrx.c:271-387] -> ice_clean_tx_irq()`

1. Walk from `next_to_clean` toward `next_to_use`
2. Check `eop_desc->cmd_type_offset_bsz` for DTYPE = `DESC_DONE` (0xF)
3. `smp_rmb()` before reading descriptor data
4. Free buffers, unmap DMA
5. Update `next_to_clean`

### 3.11 Rx Processing

**NAPI poll:** `[ice_txrx.c:1266-1346] -> ice_napi_poll()`
**Rx inner loop:** `[ice_txrx.c:946-1085] -> ice_clean_rx_irq()`

1. Walk from `next_to_clean`, check DD bit in `status_error0`
2. `dma_rmb()` after DD check (ensures descriptor data is fully visible)
3. Read `pkt_len` (14 bits from `pkt_len` field)
4. Run XDP program if attached
5. Build skb, process fields (checksum, hash, VLAN)
6. Deliver via `napi_gro_receive()`

**Buffer refill:** `[ice_txrx.c:825-894] -> ice_alloc_rx_bufs()`
Allocates new buffers, writes `pkt_addr` into read-format descriptors, bumps tail.

### 3.12 Flex Descriptor Configuration

**Function:** `[ice_lib.c:1782-1800] -> ice_write_qrxflxp_cntxt()`
- Read-modify-write of `QRXFLXP_CNTXT(pf_q)` register
- Sets RXDID (descriptor profile), priority, timestamp enable
- For standard NIC operation: RXDID = 2 (NIC profile with RSS hash)

---

## 4. Hardware Registers (CSRs)

**Primary definition file:** `[ice_hw_autogen.h]`
**Register access macros:** `[ice_osdep.h]`

### 4.1 Register Access

| Macro | Definition | Line |
|---|---|---|
| `wr32(a, reg, value)` | `writel(value, a->hw_addr + reg)` | ice_osdep.h:22 |
| `rd32(a, reg)` | `readl(a->hw_addr + reg)` | ice_osdep.h:23 |
| `wr64(a, reg, value)` | `writeq(value, a->hw_addr + reg)` | ice_osdep.h:24 |
| `rd64(a, reg)` | `readq(a->hw_addr + reg)` | ice_osdep.h:25 |
| `ice_flush(a)` | `rd32(a, GLGEN_STAT)` | ice_osdep.h:30 |
| `ICE_M(m, s)` | `(m##U << s)` — bitmask helper | ice_osdep.h:31 |

**BAR pointer:** `u8 __iomem *hw_addr` in `struct ice_hw` at `[ice_type.h:892]`.
All register accesses are `hw->hw_addr + offset`.

**For userspace:** Replace `writel`/`readl` with `volatile` pointer dereferences to
your mmap'd BAR0 region. On x86, MMIO to uncacheable memory is naturally ordered,
so a compiler barrier is sufficient (no `mfence`/`sfence` needed).

### 4.2 Admin Queue Registers

#### Admin Transmit Queue (ATQ)

| Register | Offset | Line | Purpose |
|---|---|---|---|
| `PF_FW_ATQBAL` | `0x00080000` | 35 | Base Address Low |
| `PF_FW_ATQBAH` | `0x00080100` | 34 | Base Address High |
| `PF_FW_ATQLEN` | `0x00080200` | 38 | Length + control bits |
| `PF_FW_ATQH` | `0x00080300` | 36 | Head pointer (FW advances) |
| `PF_FW_ATQT` | `0x00080400` | 46 | Tail pointer (driver advances = doorbell) |

ATQLEN control bits:
- `PF_FW_ATQLEN_ATQVFE_M` = BIT(28) — VF error
- `PF_FW_ATQLEN_ATQOVFL_M` = BIT(29) — overflow
- `PF_FW_ATQLEN_ATQCRIT_M` = BIT(30) — critical error
- `PF_FW_ATQLEN_ATQENABLE_M` = BIT(31) — **queue enable**

#### Admin Receive Queue (ARQ)

| Register | Offset | Line | Purpose |
|---|---|---|---|
| `PF_FW_ARQBAL` | `0x00080080` | 24 | Base Address Low |
| `PF_FW_ARQBAH` | `0x00080180` | 23 | Base Address High |
| `PF_FW_ARQLEN` | `0x00080280` | 27 | Length + control bits |
| `PF_FW_ARQH` | `0x00080380` | 25 | Head pointer (driver advances) |
| `PF_FW_ARQT` | `0x00080480` | 33 | Tail pointer (FW advances) |

Same control bit layout as ATQLEN (BIT(28-31) for VFE/OVFL/CRIT/ENABLE).

### 4.3 Tx Queue Registers

| Register | Offset Formula | Max Index | Line | Purpose |
|---|---|---|---|---|
| `QTX_COMM_DBELL(_q)` | `0x002C0000 + (_q * 4)` | 16383 | 17 | **Tx doorbell (tail)** |
| `QTX_COMM_HEAD(_q)` | `0x000E0000 + (_q * 4)` | 16383 | 18 | Tx head (HW writeback) |
| `GLCOMM_QTX_CNTX_DATA(_i)` | `0x002D2D40 + (_i * 4)` | 5 | 391 | Tx context data (indirect) |
| `GLCOMM_QTX_CNTX_CTL` | `0x002D2DC8` | — | 383 | Tx context control (indirect) |
| `PFLAN_TX_QALLOC` | `0x001D2580` | — | 403 | Tx queue base allocation |

**Tx queue enable/disable:** Done via AQ commands (`ADD_TXQS` / `DIS_TXQS`), NOT
direct register writes. This is different from Rx.

**Tx context programming** (indirect register access):
- Write context words to `GLCOMM_QTX_CNTX_DATA(0..5)` (`[ice_common.c:1652-1687]`)
- Set CMD_WRITE + queue_id + CMD_EXEC in `GLCOMM_QTX_CNTX_CTL`

### 4.4 Rx Queue Registers

| Register | Offset Formula | Max Index | Line | Purpose |
|---|---|---|---|---|
| `QRX_TAIL(_q)` | `0x00290000 + (_q * 4)` | 2047 | 288 | **Rx tail (refill doorbell)** |
| `QRX_CTRL(_q)` | `0x00120000 + (_q * 4)` | 2047 | 281 | Rx queue enable/disable |
| `QRX_CONTEXT(_i, _q)` | `0x00280000 + (_i * 8192 + _q * 4)` | — | 280 | Rx queue context (direct) |
| `QRXFLXP_CNTXT(_q)` | `0x00480000 + (_q * 4)` | 2047 | 146 | Flex descriptor config |

**QRX_CTRL bits:**
- `QRX_CTRL_QENA_REQ_M` = BIT(0) — request enable/disable
- `QRX_CTRL_QENA_STAT_M` = BIT(2) — actual HW status

**Rx queue enable flow** (`[ice_base.c:839-865] -> ice_vsi_ctrl_one_rx_ring`):
1. Read `QRX_CTRL(pf_q)`
2. Set/clear `QENA_REQ_M`
3. Write back
4. Poll `QENA_STAT_M` until it matches requested state

### 4.5 Reset Registers

| Register | Offset | Line | Purpose |
|---|---|---|---|
| `PFGEN_CTRL` | `0x00091000` | 173 | PF software reset trigger |
| `GLGEN_RTRIG` | `0x000B8190` | 166 | Core/Global reset trigger |
| `GLGEN_RSTAT` | `0x000B8188` | 159 | Reset status |
| `GLNVM_ULD` | `0x000B6008` | 374 | NVM/reset-done status bits |
| `GL_MNG_FWSM` | `0x000B6134` | 367 | FW loading status |
| `GLGEN_RSTCTL` | `0x000B8180` | 161 | Reset control/delay |

**Reset trigger bits:**
- `PFGEN_CTRL_PFSWR_M` = BIT(0) — PF software reset (self-clearing)
- `GLGEN_RTRIG_CORER_M` = BIT(0) — Core reset
- `GLGEN_RTRIG_GLOBR_M` = BIT(1) — Global reset

**Reset status bits:**
- `GLGEN_RSTAT_DEVSTATE_M` = bits [1:0] — device state (0 = ready)
- `GL_MNG_FWSM_FW_LOADING_M` = BIT(30) — FW still loading

### 4.6 Interrupt Registers

| Register | Offset Formula | Line | Purpose |
|---|---|---|---|
| `GLINT_DYN_CTL(_v)` | `0x00160000 + (_v * 4)` | 194 | Per-vector dynamic control |
| `GLINT_CTL` | `0x0016CC54` | 182 | Global interrupt control |
| `QINT_RQCTL(_q)` | `0x00150000 + (_q * 4)` | 251 | Rx queue → interrupt mapping |
| `QINT_TQCTL(_q)` | `0x00140000 + (_q * 4)` | 257 | Tx queue → interrupt mapping |
| `PFINT_OICR` | `0x0016CA00` | 229 | Other Interrupt Cause Register |
| `PFINT_OICR_ENA` | `0x0016CA10` | 237 | OICR enable mask |

**GLINT_DYN_CTL bits:**
- `INTENA_M` BIT(0) — interrupt enable
- `CLEARPBA_M` BIT(1) — clear pending bit
- `SWINT_TRIG_M` BIT(2) — software interrupt trigger
- `ITR_INDX_M` bits [4:3] — ITR index select
- `INTERVAL_M` bits [16:5] — ITR interval value
- `WB_ON_ITR_M` BIT(30) — write-back on ITR

**For polling-mode userspace:** You likely want to disable all interrupts. Write
`GLINT_DYN_CTL` with `INTENA=0` for each vector. For VFIO, eventfds may still
be useful for the Admin Queue completion events.

### 4.7 Register Quick Reference for Userspace Driver

| Operation | Register | Offset | Access Pattern |
|---|---|---|---|
| **Tx doorbell** | `QTX_COMM_DBELL(q)` | `0x002C0000 + q*4` | Write tail index (after wmb) |
| **Tx head read** | `QTX_COMM_HEAD(q)` | `0x000E0000 + q*4` | Read current HW head |
| **Rx refill tail** | `QRX_TAIL(q)` | `0x00290000 + q*4` | Write (8-aligned, after wmb) |
| **Rx queue enable** | `QRX_CTRL(q)` | `0x00120000 + q*4` | Set BIT(0), poll BIT(2) |
| **Rx queue context** | `QRX_CONTEXT(i, q)` | `0x00280000 + i*8192 + q*4` | Direct write |
| **Flex desc config** | `QRXFLXP_CNTXT(q)` | `0x00480000 + q*4` | Set RXDID, priority |
| **AQ send tail** | `PF_FW_ATQT` | `0x00080400` | Write to submit AQ cmds |
| **AQ recv tail** | `PF_FW_ARQT` | `0x00080480` | Read for async events |
| **PF reset** | `PFGEN_CTRL` | `0x00091000` | Write BIT(0), poll until clear |
| **Reset status** | `GLGEN_RSTAT` | `0x000B8188` | Poll bits [1:0] == 0 |
| **NVM done** | `GLNVM_ULD` | `0x000B6008` | Poll done bits |
| **Flush writes** | `GLGEN_STAT` | `0x000B612C` | Read to flush posted MMIO |
| **Interrupt ctl** | `GLINT_DYN_CTL(v)` | `0x00160000 + v*4` | Disable for polling mode |

---

## Appendix A: Endianness & Struct Packing Notes

- **All AQ descriptor fields** are little-endian (`__le16`, `__le32`). On x86 (LE native),
  `cpu_to_le16()` is a no-op. For portability, always use explicit conversion.
- **All Tx/Rx descriptor fields** are little-endian.
- **AQ payload structs** in `ice_adminq_cmd.h` use `__packed` attribute on most structs.
  When allocating these in userspace, use `__attribute__((packed))` (C) or `#[repr(C, packed)]` (Rust).
- **Queue context fields** are packed into bit arrays (not byte-aligned structs).
  Use `ice_set_ctx()` / `ice_pack_rxq_ctx()` patterns — they write individual bits
  into a `u8[]` buffer using the field width/LSB tables.

## Appendix B: AQ Command Submission Pattern

Minimal pseudocode for sending an AQ command from userspace:

```
1. Acquire send queue lock
2. Get next_to_use index from SQ ring
3. Copy descriptor to SQ ring[next_to_use]
4. If indirect (BUF flag set):
   a. Copy data to SQ DMA buffer[next_to_use]
   b. Set addr_high/addr_low in descriptor to DMA buffer phys addr
5. If host→FW (RD flag set): copy input data to DMA buffer
6. Advance next_to_use (wrap at ring size)
7. Write next_to_use to PF_FW_ATQT (tail register) — this is the doorbell
8. Poll descriptor flags for DD bit (completion)
9. On DD: read retval for error, copy response data if needed
10. Advance next_to_clean
11. Release lock
```

Key timing: FW typically completes AQ commands within microseconds. The kernel
driver polls with a configurable timeout (default ~250ms for safety).
