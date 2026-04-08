# FreeBSD ICE Driver — Hardware Protocol Map

> Comprehensive index into the FreeBSD `ice(4)` driver for the Intel E810 NIC.
> All paths are relative to `code_refs/freebsd-ice/` unless otherwise noted.
> The FreeBSD driver is built on the iflib framework; shared common code files
> (`ice_common.c`, `ice_controlq.c`, etc.) are identical to the Linux base layer.

---

## Table of Contents

1. [Driver Framework & Initialization](#1-driver-framework--initialization)
2. [Data Path Tx/Rx](#2-data-path-txrx)
3. [OS Abstraction Layer](#3-os-abstraction-layer)
4. [Feature Modules](#4-feature-modules)
5. [Shared/Common Code](#5-sharedcommon-code)
6. [Hardware Definitions](#6-hardware-definitions)
7. [Key Differences from Linux ICE Driver](#7-key-differences-from-linux-ice-driver)

---

## 1. Driver Framework & Initialization

The FreeBSD driver is built on the **iflib** framework — a shared infrastructure for
network drivers that manages descriptor rings, interrupt registration, and the
if_transmit/if_input paths. The driver plugs in via callback tables rather than
directly implementing `ndo_*` ops.

### 1.1 Registration & Module Init

**`if_ice_iflib.c`** (4626 lines) — Main driver file, iflib integration point.

| Symbol | Type | Line | Purpose |
|--------|------|------|-------------|
| `ice_methods[]` | `device_method_t[]` | 161 | Device method table (DEVICE_PROBE, DEVICE_ATTACH, etc.) |
| `ice_iflib_methods[]` | `device_method_t[]` | 186 | iflib callback table (all `isc_*` methods) |
| `ice_driver` | `driver_t` | 230 | FreeBSD driver struct (name="ice", methods, size) |
| `ice_iflib_driver` | `driver_t` | 242 | iflib driver struct |
| `ice_sctx` | `struct if_shared_ctx` | 260 | Shared context: queue alignment, max sizes, TSO config, desc count limits, vendor info, flags |
| `DRIVER_MODULE()` | macro | 319 | Registers `ice` driver on PCI bus |

**`ice_sctx` notable fields** (`if_ice_iflib.c:260`):
- `.isc_q_align = PAGE_SIZE` — descriptor ring alignment
- `.isc_tx_maxsize = ICE_MAX_FRAME_SIZE` — max Tx frame
- `.isc_tso_maxsize = ICE_TSO_SIZE + sizeof(struct ether_vlan_header)`
- `.isc_nfl = 1, .isc_ntxqs = 1, .isc_nrxqs = 1` — single free list, one Tx/Rx ring per queue
- `.isc_admin_intrcnt = 1` — one admin interrupt
- `.isc_flags = IFLIB_NEED_SCRATCH | IFLIB_TSO_INIT_IP | IFLIB_ADMIN_ALWAYS_RUN | IFLIB_SKIP_MSIX`
- `.isc_nrxd_min/max/default` — {ICE_MIN_DESC_COUNT} / {ICE_IFLIB_MAX_DESC_COUNT=4096} / {ICE_DEFAULT_DESC_COUNT}

**`ice_lib.c`** (12082 lines) — Module lifecycle:
| Function | Line | Purpose |
|----------|------|-------------|
| `ice_module_init()` | 9997 | Called at module load, initializes RDMA subsystem |
| `ice_module_exit()` | 10014 | Called at module unload, tears down RDMA |

### 1.2 Attach / Detach Lifecycle

All functions in `if_ice_iflib.c` unless noted otherwise.

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_register()` | 374 | DEVICE_REGISTER — provides `ice_sctx` to iflib |
| `ice_setup_scctx()` | 387 | Configures per-device softc context (ntxqs, nrxqs, MSI-X count, TSO params) |
| `ice_if_attach_pre()` | 478 | **Primary attach** — PCI BAR mapping, `ice_init_hw()`, firmware version check, resource managers init, PF VSI setup, MSI-X allocation, MAC filter, capabilities query |
| `ice_attach_pre_recovery_mode()` | 702 | Attach path when FW is in recovery mode |
| `ice_if_attach_post()` | 781 | **Post-attach** — VSI init (`ice_initialize_vsi`), RSS config, RDMA attach, link state init, admin timer start, sysctl registration |
| `ice_if_detach()` | 964 | Full teardown — RDMA detach, timers, IRQs, VSI release, `ice_deinit_hw()`, BAR unmap |
| `ice_if_suspend()` | 3338 | Power management suspend |
| `ice_if_resume()` | 3362 | Power management resume |

**Attach sequence** (`ice_if_attach_pre`, line 478):
1. `ice_map_bar()` — Map BAR0
2. `ice_set_ctrlq_len()` — Set admin/mailbox queue lengths
3. `ice_init_hw()` — Full hardware init (shared code)
4. `ice_init_device_features()` — Detect supported features (SR-IOV, RDMA, etc.)
5. `ice_alloc_vsi()` / `ice_setup_pf_vsi()` — Create PF VSI
6. `ice_resmgr_init()` — Init Tx/Rx/interrupt resource managers
7. `ice_allocate_msix()` — Allocate MSI-X vectors
8. `ice_add_vsi_mac_filter()` — Add default MAC

### 1.3 Init / Stop (Interface Up/Down)

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_if_init()` | 2067 | **Interface up** — configure Tx/Rx queues, enable queues, set MAC filters, configure interrupts, set link active |
| `ice_if_stop()` | 3134 | **Interface down** — disable Tx/Rx queues, disable interrupts |

**`ice_if_init` sequence** (line 2067):
1. `ice_cfg_vsi_for_tx()` — Program Tx queue contexts via AQ
2. `ice_cfg_vsi_for_rx()` — Program Rx queue contexts
3. `ice_control_rx_queue()` — Enable each Rx queue (set `QRX_CTRL.QENA_REQ`)
4. `ice_configure_all_rxq_interrupts()` — Wire Rx queues to MSI-X vectors
5. `ice_flush_rxq_interrupts()` / `ice_flush_txq_interrupts()` — Clear stale cause bits
6. `ice_add_vsi_mac_filter()` — Ensure default MAC is programmed
7. `ice_set_state(ICE_STATE_DRIVER_INITIALIZED)`

### 1.4 Queue Allocation

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_if_tx_queues_alloc()` | 1061 | Allocates `ice_tx_queue` array, assigns descriptor ring base addresses and `tx_rsq` writeback tracking |
| `ice_if_rx_queues_alloc()` | 1153 | Allocates `ice_rx_queue` array, assigns flex descriptor ring base addresses |
| `ice_if_queues_free()` | 1231 | Frees both Tx and Rx queue arrays |

### 1.5 Interrupt Management

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_msix_que()` | 1277 | MSI-X handler for Rx queues — calls `iflib_rx_intr_deferred()` |
| `ice_msix_admin()` | 1295 | MSI-X handler for admin — reads `PFINT_OICR`, sets state flags for VFLR/MDD/reset/controlq events, signals RDMA PE interrupt |
| `ice_allocate_msix()` | 1424 | Calculates MSI-X vector distribution (LAN vs RDMA), allocates resources |
| `ice_if_msix_intr_assign()` | 1632 | Assigns MSI-X vectors to admin and Rx queues via iflib |
| `ice_if_intr_enable()` | 1769 | Enables admin interrupt (`PFINT_OICR_ENA`), enables all Rx queue interrupts |
| `ice_if_intr_disable()` | 1796 | Disables admin and all queue interrupts |

**Interrupt enable/disable inlines** (`ice_lib.h`):
| Function | Line | Purpose |
|----------|------|-------------|
| `ice_enable_intr()` | 848 | Writes `GLINT_DYN_CTL` with `INTENA_M \| CLEARPBA_M` |
| `ice_disable_intr()` | 866 | Writes `GLINT_DYN_CTL` with INTENA cleared |
| `ice_is_tx_desc_done()` | 883 | Checks `DTYPE == DESC_DONE` in Tx descriptor |

### 1.6 Interface Configuration Callbacks

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_if_mtu_set()` | 1741 | Sets MTU, updates `max_frame_size` |
| `ice_if_promisc_set()` | 1894 | Configures unicast/multicast/VLAN promiscuous via AQ |
| `ice_if_media_change()` | 1961 | Handles media type change request |
| `ice_if_media_status()` | 1978 | Reports current media/link status |
| `ice_if_multi_set()` | 3044 | Syncs multicast filter list |
| `ice_if_vlan_register()` | 3074 | Adds VLAN filter via `ice_add_vlan()` |
| `ice_if_vlan_unregister()` | 3104 | Removes VLAN filter |
| `ice_if_get_counter()` | 3203 | Returns interface statistics counters |

### 1.7 Timer & Admin Task

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_if_timer()` | 2244 | iflib periodic timer — requests admin task if events pending |
| `ice_admin_timer()` | 2289 | Callout timer — fires every 250ms, schedules admin task |
| `ice_if_update_admin_status()` | 2412 | **Admin task** — processes control queue events, handles resets, link changes, MDD, VFLR, FW logging |

### 1.8 Reset Handling

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_prepare_for_reset()` | 2511 | Pre-reset — disable Tx/Rx, RDMA stop, save state |
| `ice_rebuild_pf_vsi_qmap()` | 2558 | Rebuild PF VSI queue map after reset |
| `ice_rebuild_recovery_mode()` | 2613 | Minimal rebuild in recovery mode |
| `ice_rebuild()` | 2650 | **Full rebuild** — re-init HW, restore VSI/filters/RSS, restart RDMA |
| `ice_handle_reset_event()` | 2864 | Dispatches reset: calls prepare, waits, then rebuilds |

### 1.9 Feature Detection

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_init_device_features()` | 2968 | Populates `feat_cap`/`feat_en` bitmaps based on HW caps |

**`ice_features.h`** (102 lines):
```
enum feat_list {                          // line 55
    ICE_FEATURE_SRIOV,
    ICE_FEATURE_RSS,
    ICE_FEATURE_NETMAP,
    ICE_FEATURE_FDIR,
    ICE_FEATURE_MSI,
    ICE_FEATURE_MSIX,
    ICE_FEATURE_RDMA,
    ICE_FEATURE_SAFE_MODE,
    ICE_FEATURE_LENIENT_LINK_MODE,
    ICE_FEATURE_DEFAULT_OVERRIDE,
    ICE_FEATURE_COUNT
};
```

### 1.10 Mirror / Subinterface Support

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_subif_methods[]` | 3505 | Device methods for mirror subinterface |
| `ice_iflib_subif_methods[]` | 3521 | iflib methods for mirror subinterface |
| `ice_subif_sctx` | 3558 | Shared context for subinterface |
| `ice_subif_setup_scctx()` | 3599 | Configure subinterface softc context |
| `ice_subif_if_attach_pre()` | 3627 | Subinterface attach |
| `ice_destroy_mirror_interface()` | 3658 | Tear down mirror interface |
| `ice_setup_mirror_vsi()` | 3722 | Create mirror VSI |
| `ice_create_mirror_interface()` | 3816 | Create mirror network interface |
| `ice_wire_mirror_intrs()` | 3920 | Wire mirror interrupts |
| `ice_subif_rebuild()` | 3984 | Rebuild mirror after reset |
| `ice_subif_if_tx_queues_alloc()` | 4096 | Allocate mirror Tx queues |
| `ice_subif_if_rx_queues_alloc()` | 4180 | Allocate mirror Rx queues |
| `ice_subif_if_msix_intr_assign()` | 4236 | Assign mirror MSI-X vectors |
| `ice_subif_if_init()` | 4397 | Mirror interface up |
| `ice_subif_if_stop()` | 4476 | Mirror interface down |
| `ice_subif_if_queues_free()` | 4562 | Free mirror queues |

### 1.11 SR-IOV Wrappers (in if_ice_iflib.c)

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_if_iov_init()` | 3440 | iflib IOV init callback → `ice_iov_init()` |
| `ice_if_iov_uninit()` | 3456 | iflib IOV uninit callback → `ice_iov_uninit()` |
| `ice_if_iov_vf_add()` | 3475 | iflib VF add callback → `ice_iov_add_vf()` |
| `ice_if_vflr_handle()` | 3492 | iflib VFLR callback → `ice_iov_handle_vflr()` |

### 1.12 Key Structures

#### `struct ice_softc` — `ice_iflib.h:264`

Main per-device structure. Key fields:

| Field | Type | Line | Purpose |
|-------|------|------|---------|
| `hw` | `struct ice_hw` | 265 | Embedded hardware abstraction (shared code) |
| `pf_vsi` | `struct ice_vsi` | 266 | Embedded PF VSI (not a pointer — stack allocated) |
| `admin_mtx` | `struct mtx` | 269 | Mutex protecting admin timer |
| `admin_timer` | `struct callout` | 270 | 250ms periodic admin callout |
| `rdma_entry` | `struct ice_rdma_entry` | 273 | RDMA peer registration entry |
| `all_vsi` | `struct ice_vsi **` | 277 | Array of all VSI pointers |
| `num_available_vsi` | `u16` | 278 | Size of VSI array |
| `dev` | `device_t` | 283 | FreeBSD device handle |
| `ctx` | `if_ctx_t` | 284 | iflib context |
| `scctx` | `if_softc_ctx_t` | 286 | iflib softc context |
| `ifp` | `struct ifnet *` | 288 | Network interface pointer |
| `stats` | `struct ice_pf_hw_stats` | 291 | Hardware statistics |
| `soft_stats` | `struct ice_pf_sw_stats` | 292 | Software statistics |
| `tx_qmgr` | `struct ice_resmgr` | 295 | Tx queue resource manager |
| `rx_qmgr` | `struct ice_resmgr` | 296 | Rx queue resource manager |
| `dev_imgr` | `struct ice_resmgr` | 299 | Device interrupt resource manager |
| `pf_imap` | `u16 *` | 300 | PF LAN interrupt mapping array |
| `lan_vectors` | `int` | 301 | Number of LAN MSI-X vectors |
| `num_irq_vectors` | `int` | 309 | Total allocated IRQ vectors |
| `irqvs` | `struct ice_irq_vector *` | 310 | IRQ vector array |
| `bar0` | `struct ice_bar_info` | 313 | BAR0 mapping info |
| `link_up` | `bool` | 316 | Current link state |
| `enable_tx_fc_filter` | `bool` | 319 | Tx flow control filter enabled |
| `enable_tx_lldp_filter` | `bool` | 320 | Tx LLDP filter enabled |
| `state` | `u32` | 334 | Atomic driver state bitmap (see `enum ice_state`) |
| `feat_cap` | `ice_bitmap` | 344 | Feature capability bitmap |
| `feat_en` | `ice_bitmap` | 345 | Feature enabled bitmap |
| `vfs` | `struct ice_vf *` | 348 | VF array (PCI_IOV only) |
| `num_vfs` | `u16` | 349 | Active VF count (PCI_IOV only) |
| `mirr_if` | `struct ice_mirr_if *` | 353 | Mirror interface pointer |

#### `struct ice_vsi` — `ice_lib.h:556`

Virtual Station Interface — queue ownership and configuration.

| Field | Type | Line | Purpose |
|-------|------|------|---------|
| `sc` | `struct ice_softc *` | 558 | Back-pointer to parent softc |
| `dynamic` | `bool` | 560 | Dynamically allocated (vs embedded `pf_vsi`) |
| `type` | `enum ice_vsi_type` | 562 | VSI type (PF, VF, etc.) |
| `idx` | `u16` | 563 | Index in `sc->all_vsi[]` |
| `tx_qmap` / `rx_qmap` | `u16 *` | 565-566 | VSI-local to PF-global queue index mapping |
| `qmap_type` | `enum ice_resmgr_alloc_type` | 568 | Contiguous vs scattered allocation |
| `tx_queues` | `struct ice_tx_queue *` | 570 | Tx queue array |
| `rx_queues` | `struct ice_rx_queue *` | 571 | Rx queue array |
| `num_tx_queues` / `num_rx_queues` | `int` | 573-574 | Queue counts |
| `rx_itr` / `tx_itr` | `int16_t` | 577-578 | Interrupt throttle values |
| `rss_table_size` | `u16` | 581 | Hardware RSS table size |
| `max_frame_size` | `int` | 584 | Maximum frame size |
| `info` | `struct ice_aqc_vsi_props` | 587 | VSI properties from firmware |
| `num_tcs` / `tc_map` | `u8` / `u16` | 590-591 | DCB traffic class config |
| `tc_info[]` | `struct ice_tc_info[8]` | 593 | Per-TC queue offset/count |
| `hw_stats` | `struct ice_vsi_hw_stats` | 608 | Per-VSI hardware statistics |
| `mirror_src_vsi` | `u16` | 611 | Mirror source VSI number |
| `rule_mir_ingress` / `rule_mir_egress` | `u16` | 612-613 | Mirror rule IDs |

#### `struct ice_tx_queue` — `ice_iflib.h:147`

| Field | Type | Line | Purpose |
|-------|------|------|---------|
| `vsi` | `struct ice_vsi *` | 148 | Back-pointer to owning VSI |
| `tx_base` | `struct ice_tx_desc *` | 149 | Virtual address of descriptor ring |
| `tx_paddr` | `bus_addr_t` | 150 | Physical address of descriptor ring |
| `stats` | `struct tx_stats` | 151 | Queue-level Tx statistics |
| `desc_count` | `u16` | 152 | Number of descriptors in ring |
| `tail` | `u32` | 153 | Tail register offset |
| `q_teid` | `u32` | 155 | Tx queue TEID from firmware |
| `me` | `u32` | 156 | Queue index |
| `q_handle` | `u16` | 157 | Queue index within TC |
| `tc` | `u8` | 158 | Traffic class |
| `tx_rsq` | `qidx_t *` | 164 | Report status descriptor tracking array |
| `tx_rs_cidx` | `qidx_t` | 165 | Consumer index for RS tracking |
| `tx_rs_pidx` | `qidx_t` | 166 | Producer index for RS tracking |
| `tx_cidx_processed` | `qidx_t` | 167 | Last processed consumer index |

#### `struct ice_rx_queue` — `ice_iflib.h:189`

| Field | Type | Line | Purpose |
|-------|------|------|---------|
| `vsi` | `struct ice_vsi *` | 190 | Back-pointer to owning VSI |
| `rx_base` | `union ice_32b_rx_flex_desc *` | 191 | Virtual address of Rx descriptor ring (32-byte flex format) |
| `rx_paddr` | `bus_addr_t` | 192 | Physical address of Rx descriptor ring |
| `stats` | `struct rx_stats` | 193 | Queue-level Rx statistics |
| `desc_count` | `u16` | 194 | Number of descriptors |
| `tail` | `u32` | 195 | Tail register offset (`QRX_TAIL`) |
| `me` | `u32` | 197 | Queue index |

#### `struct ice_irq_vector` — `ice_iflib.h:121`

| Field | Type | Line | Purpose |
|-------|------|------|---------|
| `me` | `u32` | 122 | Vector index |
| `irq` | `struct if_irq` | 124 | iflib IRQ handle |

#### `struct ice_mirr_if` — `ice_iflib.h:210`

| Field | Type | Line | Purpose |
|-------|------|------|---------|
| `back` | `struct ice_softc *` | 211 | Parent device back-pointer |
| `vsi` | `struct ice_vsi *` | 213 | Mirror VSI |
| `num_irq_vectors` | `u16` | 219 | Mirror interrupt count |
| `rx_irqvs` | `struct ice_irq_vector *` | 222 | Mirror IRQ vectors |
| `state` | `u32` | 224 | Mirror interface state |

### 1.13 Statistics Structures (`ice_lib.h`)

| Structure | Line | Key Fields |
|-----------|------|------------|
| `struct tx_stats` | 469 | `tx_bytes`, `tx_packets`, `tso`, `mss_too_small` |
| `struct rx_stats` | 484 | `rx_bytes`, `rx_packets`, `desc_errs` |
| `struct ice_vsi_hw_stats` | 498 | Current + previous `ice_eth_stats` |
| `struct ice_pf_hw_stats` | 510 | Current + previous `ice_hw_port_stats` |
| `struct ice_pf_sw_stats` | 522 | `tx_mdd_count`, `rx_mdd_count`, `tx_cso[]`, `rx_cso[]` |
| `struct ice_tc_info` | 544 | `qoffset`, `qcount_tx/rx` — per-TC queue layout |

### 1.14 Driver State Machine (`ice_lib.h`)

**`enum ice_state`** (line 694):
```
ICE_STATE_CONTROLQ_EVENT_PENDING    // AQ event needs processing
ICE_STATE_VFLR_PENDING              // VF FLR needs handling
ICE_STATE_MDD_PENDING               // Malicious driver event
ICE_STATE_RESET_OICR_RECV           // Reset OICR interrupt received
ICE_STATE_RESET_PFR_REQ             // PF reset requested
ICE_STATE_PREPARED_FOR_RESET        // Pre-reset teardown complete
ICE_STATE_SUBIF_NEEDS_REINIT        // Mirror subinterface needs reinit
ICE_STATE_RESET_FAILED              // Reset/rebuild failed
ICE_STATE_DRIVER_INITIALIZED        // Interface is up and running
ICE_STATE_NO_MEDIA                  // No media detected
ICE_STATE_RECOVERY_MODE             // FW in recovery mode
ICE_STATE_ROLLBACK_MODE             // FW in rollback mode
ICE_STATE_LINK_STATUS_REPORTED      // Link status reported to OS
ICE_STATE_ATTACHING                 // Device is attaching
ICE_STATE_DETACHING                 // Device is detaching
ICE_STATE_LINK_DEFAULT_OVERRIDE_PENDING
ICE_STATE_LLDP_RX_FLTR_FROM_DRIVER
ICE_STATE_MULTIPLE_TCS              // DCB multi-TC active
ICE_STATE_DO_FW_DEBUG_DUMP
ICE_STATE_LINK_ACTIVE_ON_DOWN
ICE_STATE_FIRST_INIT_LINK
ICE_STATE_DO_CREATE_MIRR_INTFC
ICE_STATE_DO_DESTROY_MIRR_INTFC
ICE_STATE_PHY_FW_INIT_PENDING
ICE_STATE_LAST
```

State manipulation inlines:
- `ice_set_state()` — `ice_lib.h:737`
- `ice_clear_state()` — `ice_lib.h:751`
- `ice_testandset_state()` — `ice_lib.h:766`
- `ice_testandclear_state()` — `ice_lib.h:781`
- `ice_test_state()` — `ice_lib.h:797`

### 1.15 Library Helpers (`ice_lib.c`, 12082 lines)

#### BAR Management
| Function | Line | Purpose |
|----------|------|-------------|
| `ice_map_bar()` | 278 | Maps a PCI BAR via `bus_alloc_resource_any()` |
| `ice_free_bar()` | 308 | Releases a mapped BAR |

#### Control Queue Setup
| Function | Line | Purpose |
|----------|------|-------------|
| `ice_set_ctrlq_len()` | 323 | Sets AQ len=1023, mailbox len=512 |

#### VSI Management
| Function | Line | Purpose |
|----------|------|-------------|
| `ice_alloc_vsi()` | 400 | Allocates a VSI from the `all_vsi` array |
| `ice_setup_pf_vsi()` | 435 | Configures the embedded PF VSI |
| `ice_alloc_vsi_qmap()` | 454 | Allocates queue map arrays (`tx_qmap`/`rx_qmap`) |
| `ice_initialize_vsi()` | 730 | Full VSI init: `ice_add_vsi()` AQ call, queue map setup, RSS LUT type |
| `ice_deinit_vsi()` | 810 | Tears down VSI filters, RSS config, scheduler nodes |
| `ice_release_vsi()` | 852 | Frees a VSI and its resources |

#### Media / Link Speed
| Function | Line | Purpose |
|----------|------|-------------|
| `ice_aq_speed_to_rate()` | 892 | Converts AQ link speed enum to ifmedia rate |
| `ice_add_media_types()` | 1293 | Populates ifmedia list from PHY capabilities |

#### Interrupt Configuration
| Function | Line | Purpose |
|----------|------|-------------|
| `ice_configure_rxq_interrupt()` | 1384 | Writes `QINT_RQCTL` for one Rx queue |
| `ice_configure_all_rxq_interrupts()` | 1403 | Configures all Rx queue interrupts for a VSI |
| `ice_flush_rxq_interrupts()` | 1478 | Clears stale Rx interrupt causes |
| `ice_flush_txq_interrupts()` | 1515 | Clears stale Tx interrupt causes |

#### Queue Context Programming
| Function | Line | Purpose |
|----------|------|-------------|
| `ice_setup_tx_ctx()` | 1595 | Fills `ice_tlan_ctx` from `ice_tx_queue`: base addr, qlen, PF num, DTYPE, TSO enabled |
| `ice_cfg_vsi_for_tx()` | 1656 | Programs all Tx queues: calls `ice_setup_tx_ctx()` + `ice_ena_vsi_txq()` AQ for each |
| `ice_setup_rx_ctx()` | 1724 | Programs one Rx queue context: writes `ice_rlan_ctx` via `ice_write_rxq_ctx()`, sets `QRXFLXP_CNTXT` for flex descriptor profile |
| `ice_cfg_vsi_for_rx()` | 1803 | Programs all Rx queues for a VSI |
| `ice_control_rx_queue()` | 1872 | Enables/disables individual Rx queue via `QRX_CTRL` register |

#### MAC/VLAN Filters
| Function | Line | Purpose |
|----------|------|-------------|
| `ice_add_vsi_mac_filter()` | 2011 | Adds a MAC filter to a VSI via AQ |

#### Event Processing
| Function | Line | Purpose |
|----------|------|-------------|
| `ice_process_link_event()` | 2206 | Handles link status change from AQ event |
| `ice_process_ctrlq_event()` | 2271 | Dispatches single control queue event |
| `ice_process_ctrlq()` | 2317 | Drains all pending events from a control queue |

#### Statistics
| Function | Line | Purpose |
|----------|------|-------------|
| `ice_update_vsi_hw_stats()` | 2586 | Reads per-VSI stat registers |
| `ice_update_pf_stats()` | 2654 | Reads PF-level port statistics |

#### RSS Configuration
| Function | Line | Purpose |
|----------|------|-------------|
| `ice_set_rss_key()` | 7350 | Programs RSS key via AQ |
| `ice_set_rss_flow_flds()` | 7384 | Configures RSS hash fields per flow type |
| `ice_set_rss_lut()` | 7470 | Programs RSS lookup table via AQ |
| `ice_clean_vsi_rss_cfg()` | 7885 | Removes VSI RSS configuration |

#### Tx Disable / DCB
| Function | Line | Purpose |
|----------|------|-------------|
| `ice_vsi_disable_tx()` | 7040 | Disables all Tx queues for a VSI |
| `ice_stop_pf_vsi()` | 8741 | Stops PF VSI (disable queues) |
| `ice_vsi_setup_q_map()` | 8761 | Sets up VSI queue map with TC information |
| `ice_pf_vsi_cfg_tc()` | 8855 | Configures traffic classes for PF VSI |
| `ice_dcb_recfg()` | 8958 | Full DCB reconfiguration |

#### PHY / Link Management
| Function | Line | Purpose |
|----------|------|-------------|
| `ice_apply_saved_phy_cfg()` | 9737 | Applies saved PHY configuration |
| `ice_init_saved_phy_cfg()` | 9956 | Saves current PHY configuration from firmware |

### 1.16 Key Constants (`ice_lib.h`)

| Define | Value | Line |
|--------|-------|------|
| `DBA_ALIGN` | 128 | 143 |
| `ICE_TSO_SIZE` | (varies) | ~150 |
| `ICE_MAX_TX_SEGS` | 8 | ~160 |
| `ICE_MAX_TSO_SEGS` | 128 | ~166 |
| `ICE_AQ_LEN` | 1023 | 221 |
| `ICE_MBXQ_LEN` | 512 | 223 |
| `ICE_IFLIB_MAX_DESC_COUNT` | 4096 | `ice_iflib.h:107` |

### 1.17 Enums (`ice_lib.h`)

| Enum | Line | Values |
|------|------|--------|
| `enum ice_dyn_idx_t` | 309 | `ICE_ITR_0`, `ICE_ITR_1`, `ICE_ITR_2`, `ICE_ITR_NONE` — ITR register indexes |
| `enum ice_rx_dtype` | 368 | `ICE_RX_DTYPE_NO_SPLIT`, `ICE_RX_DTYPE_HEADER_SPLIT`, `ICE_RX_DTYPE_SPLIT_ALWAYS` |
| `enum ice_rx_cso_stat` | 434 | Rx checksum offload status counters |
| `enum ice_tx_cso_stat` | 452 | Tx checksum offload status counters |

---

## 2. Data Path Tx/Rx

### 2.1 iflib Tx/Rx Operations Table

**`ice_iflib_txrx.c`** (750 lines) — All data path callbacks for iflib.

**`struct if_txrx ice_txrx`** (line 92):
```c
struct if_txrx ice_txrx = {
    .ift_txd_encap      = ice_ift_txd_encap,
    .ift_txd_flush      = ice_ift_txd_flush,
    .ift_txd_credits_update = ice_ift_txd_credits_update,
    .ift_rxd_available   = ice_ift_rxd_available,
    .ift_rxd_pkt_get     = ice_ift_rxd_pkt_get,
    .ift_rxd_refill      = ice_ift_rxd_refill,
    .ift_rxd_flush       = ice_ift_rxd_flush,
    .ift_txd_queue_select = ice_ift_queue_select,
};
```

**`struct if_txrx ice_subif_txrx`** (line 111) — Mirror subinterface variant.

### 2.2 Transmit Path

| Function | Line | Purpose |
|----------|------|-------------|
| `_ice_ift_txd_encap()` | 135 | **Core Tx encoding** — builds Tx descriptors from `if_pkt_info_t`. Handles TSO context descriptors, checksum offload, and data descriptors. Manages RS (report status) bit placement for completion tracking. |
| `ice_ift_txd_encap()` | 208 | Wrapper: extracts `ice_tx_queue` from iflib arg, calls `_ice_ift_txd_encap()` |
| `ice_ift_txd_flush()` | 226 | **Tx doorbell** — writes `QTX_COMM_DBELL` to kick hardware: `wr32(hw, txq->tail, pidx)` |
| `_ice_ift_txd_credits_update()` | 250 | **Tx completion** — reads `tx_rsq[]` to find completed descriptors by checking `DTYPE_DESC_DONE` at RS positions. Returns number of freed descriptors. |
| `ice_ift_queue_select()` | 559 | **DCB queue selection** — maps packets to TC-specific queues based on VLAN PCP priority |

**Tx encoding flow** (`_ice_ift_txd_encap`, line 135):
1. Check for TSO → `ice_tso_detect_sparse()` to verify segment layout
2. If TSO → `ice_tso_setup()` writes context descriptor (`ice_tx_ctx_desc`)
3. Call `ice_tx_setup_offload()` for checksum offload bits
4. Write data descriptors with buffer addresses and `cmd_type_offset_bsz`
5. Set RS bit on last descriptor, record in `tx_rsq[tx_rs_pidx]`

**Tx subinterface wrappers**:
| Function | Line | Purpose |
|----------|------|-------------|
| `ice_ift_txd_encap_subif()` | 641 | Mirror Tx encap |
| `ice_ift_txd_flush_subif()` | 660 | Mirror Tx flush |

### 2.3 Receive Path

| Function | Line | Purpose |
|----------|------|-------------|
| `_ice_ift_rxd_available()` | 323 | Scans Rx ring from `pidx` checking DD (descriptor done) bit in flex descriptors. Returns count of available packets (handles multi-fragment via EOP bit). |
| `_ice_ift_rxd_pkt_get()` | 392 | **Core Rx extraction** — reads flex descriptor, extracts: packet length, VLAN tag (from `l2tag1`), RSS hash (from `rss_hash`), RSS hash type (via `ice_ptype_to_hash()`), checksum status (via `ice_rx_checksum()`). Handles multi-fragment packets. |
| `_ice_ift_rxd_refill()` | 499 | Writes packet buffer physical addresses back to Rx descriptors (`pkt_addr` field). Zero-initializes status bits. |
| `_ice_ift_rxd_flush()` | 542 | **Rx doorbell** — writes `QRX_TAIL` to advance hardware tail: `wr32(hw, rxq->tail, pidx)` |

**Rx packet extraction flow** (`_ice_ift_rxd_pkt_get`, line 392):
1. Read `ice_32b_rx_flex_desc` at current index
2. Extract `status0` — check `ICE_RX_FLEX_DESC_STATUS0_DD_S` and `ICE_RX_FLEX_DESC_STATUS0_EOF_S`
3. Read `pkt_len` from descriptor
4. Extract `ptype` → `ice_ptype_to_hash()` for RSS flow type
5. Check `status0` for L2TAG1 presence → extract VLAN tag
6. Call `ice_rx_checksum()` for offload status
7. Read `rss_hash` field → set `M_HASHTYPE_*` on mbuf

### 2.4 Tx/Rx Inline Helpers (`ice_common_txrx.h`, 423 lines)

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_tso_detect_sparse()` | 63 | Checks if TSO segment crosses too many DMA boundaries |
| `ice_tso_setup()` | 145 | Writes TSO context descriptor (`ice_tx_ctx_desc`) with MSS, TSO length, tunnel params |
| `ice_tx_setup_offload()` | 192 | Sets up Tx checksum offload cmd/offset fields based on `ipi_csum_flags` (IP, TCP, UDP, SCTP) |
| `ice_rx_checksum()` | 272 | Verifies Rx checksum results from flex descriptor status bits. Sets `CSUM_IP_CHECKED`/`CSUM_IP_VALID`/`CSUM_L4_VALID` flags. |
| `ice_ptype_to_hash()` | 383 | Maps hardware ptype to FreeBSD `M_HASHTYPE_*` values using `ice_ptype_lkup[]` table |

### 2.5 Recovery Mode Tx/Rx (`ice_iflib_recovery_txrx.c`, 187 lines)

**`struct if_txrx ice_recovery_txrx`** (line 63) — All callbacks are no-ops. Used when firmware is in recovery mode and no data path is available.

### 2.6 Descriptor Formats (`ice_lan_tx_rx.h`)

#### Rx Descriptors

| Structure/Union | Line | Purpose |
|-----------------|------|-------------|
| `union ice_16byte_rx_desc` | 37 | Legacy 16-byte Rx descriptor (read/writeback) |
| `union ice_32byte_rx_desc` | 60 | Legacy 32-byte Rx descriptor |
| `union ice_32b_rx_flex_desc` | 401 | **PRIMARY** — 32-byte flex Rx descriptor (the format actually used) |
| `struct ice_32b_rx_flex_desc_nic` | 453 | NIC profile (RXDID=2): `rss_hash`, `status_error0`, `l2tag1`, `ptype`, `pkt_len` |
| `struct ice_32b_rx_flex_desc_nic_2` | 587 | NIC profile 2 (RXDID=6): additional flex fields |

**`union ice_32b_rx_flex_desc`** key fields:
- `status_error0` (u16) — DD, EOP, L2TAG1P, checksum error bits
- `ptype` (u16) — packet type for hash/flow identification
- `pkt_len` (u16) — packet length
- `rss_hash` (u32) — RSS hash value
- `l2tag1` (u16) — VLAN tag

| Enum | Line | Purpose |
|------|------|-------------|
| `enum ice_rxdid` | 624 | Rx descriptor ID values (profile selection) |
| `enum ice_rx_flex_desc_status_error_0_bits` | 751 | Bit positions in `status_error0`: DD, EOF, L2TAG1P, L3/L4 errors |

#### Rx Queue Context

| Structure | Line | Purpose |
|-----------|------|-------------|
| `struct ice_rlan_ctx` | 818 | Rx LAN queue context — `head`, `cpuid`, `base`, `qlen`, `dbuf`, `hbuf`, `dtype`, `dsize`, `crcstrip`, `l2tsel`, `hsplit_0/1`, `showiv`, `rxmax`, `tphrdesc_ena/hdr_ena/data_ena`, `lrxqthresh` |

#### Tx Descriptors

| Structure/Enum | Line | Purpose |
|----------------|------|-------------|
| `struct ice_tx_desc` | 875 | Data Tx descriptor: `buf_addr` (u64), `cmd_type_offset_bsz` (u64) |
| `enum ice_tx_desc_dtype_value` | 883 | Descriptor types: `DATA=0`, `CTX=1`, `IPSEC=3`, `FLTR_PROG=8`, `DESC_DONE=15` |
| `enum ice_tx_desc_cmd_bits` | 896 | Command bits: `EOP`, `RS`, `RSV`, `IL2TAG1`, `IIPT_*` (IPv4/6), `L4T_*` (TCP/UDP/SCTP) |
| `struct ice_tx_ctx_desc` | 944 | Context descriptor for TSO/offload: `tunneling_params`, `l2tag2`, `rsvd`, `qw1` (dtype, cmd, TSO len, MSS) |

#### Tx Queue Context

| Structure | Line | Purpose |
|-----------|------|-------------|
| `struct ice_tlan_ctx` | 1034 | Tx LAN queue context — `base`, `port_num`, `cgd_num`, `pf_num`, `vmvf_num`, `vmvf_type`, `src_vsi`, `dest_vsi`, `tsyn_ena`, `internal_usage_flag`, `alt_vlan`, `cpuid`, `wb_mode`, `tphrd_desc/hdr/data`, `qlen`, `legacy_int` |

#### Packet Type Lookup
| Symbol | Line | Purpose |
|--------|------|-------------|
| `ice_ptype_lkup[1024]` | 1195 | Maps hardware ptype → protocol flags (outer/inner IP, TCP/UDP/SCTP) |

---

## 3. OS Abstraction Layer

### 3.1 Register Access (`ice_osdep.c`, 444 lines)

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_hw_to_dev()` | 81 | Extracts `device_t` from `ice_hw` via `back` pointer |
| `ice_debug()` | 98 | Conditional debug printf (mask-based) |
| `rd32()` | 191 | 32-bit register read: `bus_space_read_4()` |
| `rd64()` | 209 | 64-bit register read: two 32-bit reads, low then high |
| `wr32()` | 237 | 32-bit register write: `bus_space_write_4()` |
| `wr64()` | 256 | 64-bit register write: two 32-bit writes |
| `ice_usec_delay()` | 286 | Microsecond delay: `DELAY()` or `pause()` based on sleep flag |
| `ice_msec_delay()` | 304 | Millisecond delay |
| `ice_alloc_dma_mem()` | 370 | **DMA allocation** — `bus_dma_tag_create()` + `bus_dmamem_alloc()` + `bus_dmamap_load()` — produces coherent DMA memory with VA and PA |
| `ice_free_dma_mem()` | 435 | DMA free — `bus_dmamap_unload()` + `bus_dmamem_free()` + `bus_dma_tag_destroy()` |

### 3.2 OS Abstraction Types and Macros (`ice_osdep.h`, 524 lines)

#### Type Aliases (lines 328-370)
```
u8, u16, u32, u64    — unsigned integer types
s8, s16, s32, s64    — signed integer types
```

#### Register Macros
| Macro/Declaration | Line | Purpose |
|-------------------|------|-------------|
| `rd32()` / `rd64()` | 85-86 | Read declarations |
| `wr32()` / `wr64()` | 87-88 | Write declarations |
| `ice_flush()` | 90 | Read `GLGEN_STAT` to flush posted writes |

#### Memory Operations
| Macro/Function | Line | Purpose |
|----------------|------|-------------|
| `ice_calloc()` | ~104 | `malloc(count*size, M_ICE, M_ZERO\|M_NOWAIT)` |
| `ice_malloc()` | ~120 | `malloc(size, M_ICE, M_ZERO\|M_NOWAIT)` |
| `ice_memdup()` | ~135 | Allocate + copy |
| `ice_free()` | ~150 | `free(ptr, M_ICE)` |
| `ice_memset` | 162 | Macro wrapping `memset()` |
| `ice_memcpy` | 163 | Macro wrapping `memcpy()` |

#### DMA Memory Structure

**`struct ice_dma_mem`** (`ice_osdep.h:390`):
| Field | Type | Purpose |
|-------|------|---------|
| `va` | `void *` | Virtual address |
| `pa` | `bus_addr_t` | Physical (DMA) address |
| `size` | `size_t` | Allocation size |
| `tag` | `bus_dma_tag_t` | DMA tag |
| `map` | `bus_dmamap_t` | DMA map |
| `seg` | `bus_dma_segment_t` | DMA segment info |

#### Locking Primitives

**`struct ice_lock`** (`ice_osdep.h:410`):
| Field | Type | Purpose |
|-------|------|---------|
| `name` | `char[32]` | Lock name for debugging |
| `mutex` | `struct mtx` | FreeBSD mutex |

| Inline Function | Line | Purpose |
|-----------------|------|-------------|
| `ice_init_lock()` | ~424 | `mtx_init(&lock->mutex, lock->name, NULL, MTX_DEF)` |
| `ice_acquire_lock()` | ~440 | `mtx_lock(&lock->mutex)` |
| `ice_release_lock()` | ~455 | `mtx_unlock(&lock->mutex)` |
| `ice_destroy_lock()` | ~470 | `mtx_destroy(&lock->mutex)` |

#### Linked List Compatibility (lines 201-305)
Wrappers around FreeBSD `SLIST`/`LIST` macros to match shared code's `LIST_HEAD_TYPE`, `LIST_ENTRY_TYPE`, `LIST_ADD`, `LIST_DEL`, `INIT_LIST_HEAD`, etc.

#### Endian Conversion (lines 309-320)
`CPU_TO_LE16/32/64`, `LE16/32/64_TO_CPU`, `HTONL`, `NTOHL` — wrapping `htole*`/`letoh*` and `htonl`/`ntohl`.

#### Context Lock Macros (`ice_iflib.h`)
| Macro | Line | Purpose |
|-------|------|-------------|
| `ASSERT_CTX_LOCKED()` | ~71 | Assert iflib context lock held |
| `IFLIB_CTX_LOCK()` | ~80 | Acquire iflib context sx lock |
| `IFLIB_CTX_UNLOCK()` | ~87 | Release iflib context sx lock |

### 3.3 Resource Manager (`ice_resmgr.c/h`)

A **bitmap-based resource allocator** for queues and interrupts.

**`struct ice_resmgr`** (`ice_resmgr.h:77`):
| Field | Type | Purpose |
|-------|------|---------|
| `resources` | `bitstr_t *` | Bitmap of allocated/free resources |
| `num_res` | `u16` | Total number of resources |
| `contig_only` | `bool` | If true, only contiguous allocation allowed |

**`enum ice_resmgr_alloc_type`** (`ice_resmgr.h:91`):
- `ICE_RESMGR_ALLOC_CONTIGUOUS`
- `ICE_RESMGR_ALLOC_SCATTERED`

| Function | File:Line | Purpose |
|----------|-----------|-------------|
| `ice_resmgr_init()` | `ice_resmgr.c:69` | Init with scattered+contiguous support |
| `ice_resmgr_init_contig_only()` | `ice_resmgr.c:90` | Init with contiguous-only constraint |
| `ice_resmgr_destroy()` | `ice_resmgr.c:111` | Free bitmap |
| `ice_resmgr_assign_contiguous()` | `ice_resmgr.c:144` | Allocate N contiguous resources, returns start indices |
| `ice_resmgr_assign_scattered()` | `ice_resmgr.c:175` | Allocate N resources (any position) |
| `ice_resmgr_release_map()` | `ice_resmgr.c:218` | Release previously allocated resources |

**Usage pattern**: `ice_softc` has three resource managers:
- `tx_qmgr` — manages PF Tx queue indices across VSIs
- `rx_qmgr` — manages PF Rx queue indices across VSIs
- `dev_imgr` — manages MSI-X vector indices (device-level)
- `os_imgr` — manages OS-level interrupt resource IDs

### 3.4 Bit Operations (`ice_bitops.h`, 539 lines)

- `ice_bitmap_t` = `u32`
- `ice_declare_bitmap(name, size)` — declares bitmap array
- Full set of bitmap manipulation functions: `ice_set_bit()`, `ice_clear_bit()`, `ice_test_bit()`, `ice_and_bitmap()`, `ice_or_bitmap()`, `ice_is_any_bit_set()`, `ice_find_first_bit()`, `ice_find_next_bit()`, etc.

### 3.5 Other Abstraction Headers

**`ice_alloc.h`** (49 lines): `enum ice_memset_type` (`ICE_NONDMA_MEM`, `ICE_DMA_MEM`), `enum ice_memcpy_type`

**`ice_defs.h`** (70 lines): `ETH_ALEN=6`, `BIT(nr)`, `BIT_ULL(nr)`, `ICE_MAX_TRAFFIC_CLASS=8`, `ice_struct_size()`

---

## 4. Feature Modules

### 4.1 RDMA Support

#### `ice_rdma.h` (383 lines)

| Define/Struct | Line | Purpose |
|---------------|------|-------------|
| `ICE_RDMA_MAX_MSIX` | 78 | Max MSI-X vectors for RDMA (64) |
| `struct ice_rdma_info` | 105 | RDMA driver registration info (version, callbacks) |
| `struct ice_rdma_msix_mapping` | 127 | MSI-X mapping request |
| `struct ice_rdma_msix` | 141 | MSI-X vector info for RDMA |
| `struct ice_qos_params` | 198 | QoS parameters (TC config) passed to RDMA |
| `struct ice_rdma_peer` | 237 | **Peer interface** — `ifp`, `dev`, `pci_mem`, `qos`, `msix`, `mtu`, `vsi_num`, `pf_id` |
| `struct ice_rdma_qset_params` | 282 | Queue set parameters for RDMA |
| `struct ice_rdma_qset_update` | 304 | Queue set update request |
| `enum ice_rdma_event_type` | 316 | Event types: LINK_CHANGE, MTU_CHANGE, TC_CHANGE, RESET, VSI_FILTER_UPDATE, CRIT_ERR |
| `struct ice_rdma_event` | 336 | Event notification structure |
| `struct ice_rdma_request` | 368 | Request from RDMA driver (reset, msix, qset, filter) |

#### `ice_rdma_internal.h` (120 lines)

| Symbol | Line | Purpose |
|--------|------|-------------|
| `struct ice_rdma_entry` | 65 | Per-PF RDMA state: `node`, `peer`, `attached`, `ready` |
| `peer_to_entry()` | ~72 | Container macro: `ice_rdma_peer` → `ice_rdma_entry` |
| `entry_to_sc()` | ~73 | Container macro: `ice_rdma_entry` → `ice_softc` |
| `peer_to_sc()` | ~74 | Container macro: `ice_rdma_peer` → `ice_softc` |
| `struct ice_rdma_state` | 101 | Global RDMA state: `registered`, `ready`, `peer_list`, `mtx` |

#### `ice_rdma.c` (932 lines)

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_rdma_pf_reset()` | 121 | Trigger PF reset from RDMA |
| `ice_rdma_pf_msix_init()` | 143 | Initialize MSI-X vectors for RDMA peer |
| `ice_rdma_qset_register_request()` | 165 | Register RDMA queue sets with scheduler |
| `ice_rdma_update_vsi_filter()` | 297 | Update VSI filter for RDMA |
| `ice_rdma_request_handler()` | 328 | Dispatch RDMA requests |
| `ice_rdma_cp_qos_info()` | 360 | Copy QoS/DCB info to RDMA peer |
| `ice_rdma_check_version()` | 422 | Verify RDMA driver version compatibility |
| `ice_rdma_register()` | 492 | Register RDMA driver with ICE |
| `ice_rdma_unregister()` | 555 | Unregister RDMA driver |
| `ice_rdma_init()` | 593 | Init global RDMA state (called from `ice_module_init`) |
| `ice_rdma_exit()` | 609 | Cleanup global RDMA state |
| `ice_rdma_pf_attach_locked()` | 627 | Attach RDMA to a PF (locked) |
| `ice_rdma_pf_attach()` | 682 | Attach RDMA to a PF (acquires lock) |
| `ice_rdma_pf_detach_locked()` | 704 | Detach RDMA from PF (locked) |
| `ice_rdma_pf_detach()` | 741 | Detach RDMA from PF |
| `ice_rdma_pf_init()` | 757 | Initialize RDMA for PF (post interface up) |
| `ice_rdma_pf_stop()` | 786 | Stop RDMA for PF (pre interface down) |
| `ice_rdma_link_change()` | 814 | Notify RDMA of link change |
| `ice_rdma_notify_dcb_qos_change()` | 840 | Notify RDMA of QoS change |
| `ice_rdma_dcb_qos_update()` | 867 | Full RDMA QoS update |
| `ice_rdma_notify_pe_intr()` | 895 | Notify RDMA of PE interrupt |
| `ice_rdma_notify_reset()` | 920 | Notify RDMA of reset event |

#### RDMA KObj Interfaces

**`irdma_di_if.m`** (101 lines) — ICE → RDMA methods:
- `reset`, `msix_init`, `qset_register_request`, `vsi_filter_update`, `req_handler`

**`irdma_if.m`** (109 lines) — RDMA → ICE methods:
- `probe`, `open`, `close`, `remove`, `link_change`, `event_handler`

### 4.2 SR-IOV Support

#### `ice_iov.h` (125 lines)

| Symbol | Line | Purpose |
|--------|------|-------------|
| `enum ice_vf_flags` | 66 | VF state flags |
| `struct ice_vf` | 80 | Per-VF structure: `vf_num`, `vsi`, `vf_flags`, `mac`, `vf_imap` |

#### `ice_iov.c` (1856 lines)

**Lifecycle**:
| Function | Line | Purpose |
|----------|------|-------------|
| `ice_iov_attach()` | 100 | Registers IOV schema with PCI subsystem |
| `ice_iov_detach()` | 147 | Unregisters IOV schema |
| `ice_iov_init()` | 171 | Allocates VF array, creates VF VSIs |
| `ice_iov_add_vf()` | 216 | Adds a single VF — allocates VSI, MAC, queues |
| `ice_iov_uninit()` | 421 | Tears down all VFs |
| `ice_iov_get_vf()` | 200 | Returns VF by number with validation |
| `ice_iov_handle_vflr()` | 480 | Handles VF FLR (Function Level Reset) events |
| `ice_iov_ready_vf()` | 507 | Marks VF as ready, sends capabilities |
| `ice_reset_vf()` | 541 | Resets a single VF |
| `ice_iov_setup_intr_mapping()` | 1767 | Sets up VF interrupt mapping |

**Virtchnl Message Handlers** (VF ↔ PF communication):
| Function | Line | Virtchnl Opcode |
|----------|------|-----------------|
| `ice_vc_version_msg()` | 675 | `VIRTCHNL_OP_VERSION` |
| `ice_vc_get_vf_res_msg()` | 616 | `VIRTCHNL_OP_GET_VF_RESOURCES` |
| `ice_vc_add_eth_addr_msg()` | 745 | `VIRTCHNL_OP_ADD_ETH_ADDR` |
| `ice_vc_del_eth_addr_msg()` | 813 | `VIRTCHNL_OP_DEL_ETH_ADDR` |
| `ice_vc_add_vlan_msg()` | 855 | `VIRTCHNL_OP_ADD_VLAN` |
| `ice_vc_del_vlan_msg()` | 905 | `VIRTCHNL_OP_DEL_VLAN` |
| `ice_vc_cfg_vsi_qs_msg()` | 967 | `VIRTCHNL_OP_CONFIG_VSI_QUEUES` |
| `ice_vc_cfg_rss_key_msg()` | 1074 | `VIRTCHNL_OP_CONFIG_RSS_KEY` |
| `ice_vc_cfg_rss_lut_msg()` | 1127 | `VIRTCHNL_OP_CONFIG_RSS_LUT` |
| `ice_vc_set_rss_hena_msg()` | 1181 | `VIRTCHNL_OP_SET_RSS_HENA` |
| `ice_vc_enable_queues_msg()` | 1233 | `VIRTCHNL_OP_ENABLE_QUEUES` |
| `ice_vc_disable_queues_msg()` | 1298 | `VIRTCHNL_OP_DISABLE_QUEUES` |
| `ice_vc_cfg_irq_map_msg()` | 1337 | `VIRTCHNL_OP_CONFIG_IRQ_MAP` |
| `ice_vc_get_stats_msg()` | 1477 | `VIRTCHNL_OP_GET_STATS` |
| `ice_vc_cfg_promisc_mode_msg()` | 1511 | `VIRTCHNL_OP_CONFIG_PROMISCUOUS_MODE` |
| `ice_vc_notify_all_vfs_link_state()` | 1622 | Notifies all VFs of link change |
| `ice_vc_handle_vf_msg()` | 1664 | **Main dispatcher** — reads opcode, calls handler |

### 4.3 Firmware Logging

#### `ice_fwlog.h` (90 lines)

| Symbol | Line | Purpose |
|--------|------|-------------|
| `enum ice_fwlog_level` | (various) | `NONE`, `ERROR`, `WARNING`, `NORMAL`, `VERBOSE` |
| `struct ice_fwlog_module_entry` | (various) | Module ID + log level |
| `struct ice_fwlog_cfg` | (various) | Array of module entries + global config |

#### `ice_fwlog.c` (506 lines)

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_fwlog_init()` | 125 | Initialize FW logging configuration |
| `ice_aq_fwlog_set()` | 144 | AQ command to configure FW log modules |
| `ice_fwlog_supported()` | 194 | Check if FW logging is supported |
| `ice_fwlog_set()` | 213 | Set FW logging configuration |
| `ice_fwlog_update_modules()` | 273 | Update individual module log levels |
| `ice_fwlog_register()` | 328 | Register for FW log events |
| `ice_fwlog_unregister()` | 348 | Unregister from FW log events |
| `ice_aq_fwlog_get()` | 370 | AQ command to get current FW log config |
| `ice_fwlog_set_support_ena()` | 439 | Enable/disable FW log support |
| `ice_fwlog_get()` | 470 | Get current FW log configuration |
| `ice_fwlog_event_dump()` | 499 | Dump a FW log event |

#### `ice_fw_logging.c` (427 lines)

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_reconfig_fw_log()` | 80 | Reconfigure FW logging after reset |
| `ice_add_fw_logging_tunables()` | 342 | Add sysctl tunables for FW log control |
| `ice_handle_fw_log_event()` | 419 | Process incoming FW log AQ event |

### 4.4 String Helpers (`ice_strings.c`, 1186 lines)

| Function | Line | Returns |
|----------|------|---------|
| `_ice_aq_str()` | 67 | AQ error code → string |
| `_ice_status_str()` | 182 | Status code → string |
| `_ice_err_str()` | 298 | Errno → string |
| `_ice_fltr_flag_str()` | 676 | Filter flag → string |
| `_ice_log_sev_str()` | 711 | Log severity → string |
| `_ice_mdd_tx_tclan_str()` | 786 | MDD Tx TCLAN event → string |
| `_ice_mdd_tx_pqm_str()` | 875 | MDD Tx PQM event → string |
| `_ice_mdd_rx_str()` | 977 | MDD Rx event → string |
| `_ice_fw_lldp_status()` | 1156 | FW LLDP status → string |

---

## 5. Shared/Common Code

These files are shared between Linux, FreeBSD, and DPDK drivers — they contain
hardware-facing logic that is OS-independent (using osdep abstractions).

### 5.1 Hardware Init & Common Operations (`ice_common.c`, 6934 lines)

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_set_mac_type()` | 164 | Sets `hw->mac_type` from PCI device ID |
| `ice_is_e810()` | 255 | Returns true for E810 family |
| `ice_is_e830()` | 301 | Returns true for E830 family |
| `ice_clear_pf_cfg()` | 357 | AQ command to clear PF configuration |
| `ice_aq_get_phy_caps()` | 523 | AQ: get PHY capabilities |
| `ice_aq_get_link_info()` | 681 | AQ: get current link status |
| `ice_init_fltr_mgmt_struct()` | 854 | Initialize filter management (recipe lists, locks) |
| **`ice_init_hw()`** | **1016** | **CRITICAL — full hardware initialization**: set mac type, reset (PFR), init control queues, get FW version, clear PF config, get capabilities, init flow/scheduler subsystems, init filter mgmt |
| `ice_deinit_hw()` | 1198 | Undo `ice_init_hw()`: free filter lists, sched, flow, control queues |
| `ice_check_reset()` | 1223 | Poll `GLNVM_ULD` + `GLGEN_RSTAT` to verify reset complete |
| `ice_reset()` | 1343 | Trigger reset via `GLGEN_RTRIG`, wait for completion |
| `ice_write_rxq_ctx()` | 1469 | Pack `ice_rlan_ctx` → hardware format, write to `QRX_CONTEXT` registers |
| `ice_aq_send_cmd()` | 1975 | Top-level AQ command send (wraps `ice_sq_send_cmd`) |
| `ice_aq_get_fw_ver()` | 1988 | AQ: get firmware version |
| `ice_acquire_res()` | 2201 | Acquire shared/exclusive firmware resource |
| `ice_release_res()` | 2259 | Release firmware resource |
| `ice_set_safe_mode_caps()` | 3230 | Override capabilities for safe mode |
| `ice_get_caps()` | 3293 | AQ: discover device/function capabilities |
| `ice_update_link_info()` | 3666 | Update link info: get link status + PHY caps |
| `ice_set_fc()` | 3865 | Configure flow control |
| `ice_cfg_phy_fec()` | 4012 | Configure FEC mode |
| `ice_set_ctx()` | 5044 | Generic context packing (bit field → register format) |
| `ice_replay_vsi()` | 5855 | Replay VSI configuration after reset (filters, scheduler) |
| `ice_get_fw_mode()` | 6173 | Read `GL_MNG_FWSM` to determine FW mode (normal/recovery/rollback) |
| `ice_get_link_speed_based_on_phy_type()` | 3430 | PHY type bitmask → link speed |

**`ice_init_hw()` sequence** (line 1016):
1. `ice_set_mac_type()` — identify hardware variant
2. `ice_reset(ICE_RESET_PFR)` — PF function-level reset
3. `ice_create_all_ctrlq()` — init admin queue, mailbox, sideband queue
4. `ice_init_nvm()` — read NVM/Shadow RAM info
5. `ice_clear_pf_cfg()` — clear PF config in firmware
6. `ice_get_caps()` — discover hardware capabilities
7. `ice_init_hw_tbls()` — init hardware tables (flex pipeline)
8. `ice_init_fltr_mgmt_struct()` — init switch filter lists
9. `ice_sched_init_port()` — init TX scheduler tree from FW

### 5.2 Control Queue (`ice_controlq.c`, 1331 lines / `ice_controlq.h`, 140 lines)

#### Structures (`ice_controlq.h`)

| Structure | Line | Purpose |
|-----------|------|-------------|
| `enum ice_ctl_q` | 73 | Queue types: `ICE_CTL_Q_ADMIN`, `ICE_CTL_Q_MAILBOX`, `ICE_CTL_Q_SB` |
| `struct ice_ctl_q_ring` | 85 | Ring buffer: `desc_buf` (DMA), `head`, `tail`, `count`, `next_to_use/clean` |
| `struct ice_rq_event_info` | 118 | Receive queue event: `desc`, `msg_buf`, `msg_len` |
| `struct ice_ctl_q_info` | 126 | Full queue info: `sq` (send), `rq` (receive), `num_sq/rq_entries`, `sq/rq_buf_size`, `sq_lock/rq_lock` |

#### Functions (`ice_controlq.c`)

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_adminq_init_regs()` | 62 | Set admin queue register addresses (`PF_FW_ATQBAL/BAH/LEN/H/T`, `PF_FW_ARQBAL/BAH/LEN/H/T`) |
| `ice_mailbox_init_regs()` | 77 | Set mailbox queue register addresses |
| `ice_sb_init_regs()` | 90 | Set sideband queue register addresses |
| `ice_init_sq()` | 350 | Initialize send queue: alloc DMA ring + bufs, write base/len regs |
| `ice_init_rq()` | 412 | Initialize receive queue: alloc DMA ring + bufs, write base/len regs |
| `ice_aq_ver_check()` | 507 | Verify AQ API version compatibility |
| `ice_init_check_adminq()` | 591 | Post-init verification of admin queue |
| `ice_init_ctrlq()` | 629 | Init single control queue (calls init_regs + init_sq + init_rq) |
| `ice_is_sbq_supported()` | 688 | Check if sideband queue is supported |
| `ice_init_all_ctrlq()` | 763 | Init all control queues (admin + SB + mailbox) |
| `ice_shutdown_all_ctrlq()` | 738 | Shutdown all control queues |
| `ice_create_all_ctrlq()` | 828 | Create all control queues (shutdown existing + init new) |
| `ice_destroy_all_ctrlq()` | 859 | Destroy all control queues |
| `ice_clean_sq()` | 877 | Clean completed send queue entries |
| `ice_sq_send_cmd_nolock()` | 1022 | Send AQ command (no lock) — writes descriptor to SQ, bumps tail, polls for completion |
| `ice_sq_send_cmd()` | 1199 | Send AQ command (with lock) |
| `ice_fill_dflt_direct_cmd_desc()` | 1223 | Fill default direct AQ descriptor (zero + set opcode + flags) |
| `ice_clean_rq_elem()` | 1243 | Read one event from receive queue — copies descriptor + data buffer |

**Key constants** (`ice_controlq.h`):
| Define | Value | Line |
|--------|-------|------|
| `ICE_AQ_MAX_BUF_LEN` | 4096 | 38 |
| `ICE_CTL_Q_DESC(x)` | macro | 42 |

### 5.3 Switch / Filtering (`ice_switch.c/h`)

#### Structures (`ice_switch.h`, 581 lines)

| Structure | Line | Purpose |
|-----------|------|-------------|
| `struct ice_vsi_ctx` | 66 | VSI context for AQ operations: `vsi_num`, `flags`, `info` (`ice_aqc_vsi_props`) |
| `enum ice_sw_lkup_type` | 96 | Filter types: MAC, VLAN, MAC_VLAN, ETHERTYPE, PROMISC, etc. |
| `struct ice_fltr_info` | 116 | Filter descriptor: lookup type, MAC/VLAN, VSI handle, action |
| `struct ice_sw_recipe` | 276 | Switch recipe: match fields, priority, chain |
| `struct ice_fltr_mgmt_list_entry` | 386 | Linked list entry for filter management |
| `enum ice_promisc_flags` | 411 | Promiscuous mode flags |

#### Key Functions (`ice_switch.c`)

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_alloc_rss_global_lut()` | 152 | Allocate global RSS LUT |
| `ice_free_rss_global_lut()` | 187 | Free global RSS LUT |
| `ice_free_sw()` | 305 | Free switch structures |
| `ice_is_vsi_valid()` | 482 | Validate VSI handle |
| `ice_get_hw_vsi_num()` | 495 | Get HW VSI number from handle |
| `ice_get_initial_sw_cfg()` | 1067 | Get initial switch configuration from FW |
| `ice_add_mac()` | 2507 | Add MAC filter(s) |
| `ice_add_vlan()` | 2704 | Add VLAN filter(s) |
| `ice_remove_mac()` | 3119 | Remove MAC filter(s) |
| `ice_remove_vsi_fltr()` | 3857 | Remove all filters for a VSI |
| `ice_replay_all_fltr()` | 4232 | Replay all filters after reset |

### 5.4 Scheduler (`ice_sched.c/h`)

| Structure/Define | File:Line | Purpose |
|------------------|-----------|-------------|
| `struct rl_profile_params` | `ice_sched.h` | Rate limit profile parameters |
| `struct ice_sched_agg_info` | `ice_sched.h` | Aggregator scheduling info |

| Function | File:Line | Purpose |
|----------|-----------|-------------|
| `ice_free_sched_node()` | `ice_sched.c:337` | Free a scheduler tree node |
| `ice_sched_clear_port()` | `ice_sched.c:883` | Clear port-level scheduling |
| `ice_sched_cleanup_all()` | `ice_sched.c:901` | Full scheduler cleanup |
| `ice_sched_init_port()` | `ice_sched.c:1307` | Init scheduler tree from FW topology |
| `ice_sched_query_res_alloc()` | `ice_sched.c:1436` | Query scheduler resource allocation |
| `ice_rm_vsi_lan_cfg()` | `ice_sched.c:2238` | Remove VSI LAN scheduler config |
| `ice_rm_vsi_rdma_cfg()` | `ice_sched.c:2251` | Remove VSI RDMA scheduler config |

### 5.5 Flow / RSS (`ice_flow.c/h`)

#### Structures (`ice_flow.h`, 354 lines)

| Structure | Line | Purpose |
|-----------|------|-------------|
| `enum ice_flow_seg_hdr` | 76 | Flow segment headers: IPV4, IPV6, TCP, UDP, SCTP, etc. |
| `enum ice_flow_field` | 95 | Flow fields: src/dst IP, src/dst port, etc. |
| `struct ice_rss_hash_cfg` | 203 | RSS hash configuration: headers, fields, symm |
| `struct ice_flow_prof` | 275 | Flow profile: field vector, actions |
| `struct ice_rss_cfg` | 293 | RSS config entry (linked list) |

#### Key Functions (`ice_flow.c`)

| Function | Line | Purpose |
|----------|------|-------------|
| `ice_rem_vsi_rss_list()` | 1335 | Remove VSI from RSS config list |
| `ice_rem_vsi_rss_cfg()` | 1362 | Remove VSI RSS configuration |
| `ice_add_avf_rss_cfg()` | 1829 | Add AVF-compatible RSS config |
| `ice_replay_rss_cfg()` | 1921 | Replay RSS configuration after reset |

### 5.6 NVM (`ice_nvm.c/h`)

| Function | File:Line | Purpose |
|----------|-----------|-------------|
| `ice_init_nvm()` | `ice_nvm.c:1416` | Init NVM info: read Shadow RAM size, find NVM module |
| `ice_read_sr_word()` | `ice_nvm.c:701` | Read one word from Shadow RAM |
| `ice_validate_sr_checksum()` | `ice_nvm.c:1668` | Validate Shadow RAM checksum |
| `ice_nvm_write_activate()` | `ice_nvm.c:1780` | Activate NVM write (for FW update) |

### 5.7 Flex Pipeline (`ice_flex_pipe.c/h`)

| Function | File:Line | Purpose |
|----------|-----------|-------------|
| `ice_init_hw_tbls()` | `ice_flex_pipe.c:1814` | Initialize hardware tables (block info, profiles) |
| `ice_fill_blk_tbls()` | `ice_flex_pipe.c:1934` | Fill block tables from package data |
| `ice_free_hw_tbls()` | `ice_flex_pipe.c:2016` | Free hardware tables |

### 5.8 DCB (`ice_dcb.c/h`)

| Function | File:Line | Purpose |
|----------|-----------|-------------|
| `ice_init_dcb()` | `ice_dcb.c:1237` | Initialize DCB configuration from LLDP |
| `ice_cfg_lldp_mib_change()` | `ice_dcb.c:1279` | Enable/disable LLDP MIB change events |
| `ice_set_dcb_cfg()` | `ice_dcb.c:1731` | Apply DCB configuration via AQ |

### 5.9 VLAN Mode (`ice_vlan_mode.c/h`)

| Function | File:Line | Purpose |
|----------|-----------|-------------|
| `ice_is_dvm_ena()` | `ice_vlan_mode.c:142` | Check if Double VLAN Mode is enabled |
| `ice_set_vlan_mode()` | `ice_vlan_mode.c:301` | Set VLAN mode (SVM or DVM) |

### 5.10 DDP Common (`ice_ddp_common.c/h`)

**`ice_ddp_common.h`** (482 lines): `enum ice_ddp_state`, DDP package structures
**`ice_ddp_common.c`** (2551 lines): DDP package download/upload AQ commands

### 5.11 VF Mailbox (`ice_vf_mbx.c/h`)

**`ice_vf_mbx.h`** (67 lines): Mailbox function declarations
**`ice_vf_mbx.c`** (471 lines): `ice_aq_send_msg_to_vf()`, `ice_aq_send_msg_to_pf()` — PF↔VF communication via mailbox AQ

---

## 6. Hardware Definitions

### 6.1 Core Hardware Structure (`ice_type.h`, 1485 lines)

#### Enums

| Enum | Line | Key Values |
|------|------|------------|
| `enum ice_fc_mode` | 183 | `NONE`, `RX_PAUSE`, `TX_PAUSE`, `FULL` |
| `enum ice_fec_mode` | 199 | `NONE`, `RS`, `FC`, `AUTO` |
| `enum ice_mac_type` | 224 | `ICE_MAC_E810`, `ICE_MAC_E830`, `ICE_MAC_GENERIC` |
| `enum ice_media_type` | 235 | `UNKNOWN`, `FIBER`, `COPPER`, `BACKPLANE`, `CX4`, `DA`, `AUI` |
| `enum ice_vsi_type` | 337 | `ICE_VSI_PF=0`, `ICE_VSI_VF=1`, `ICE_VSI_CTRL=3`, `ICE_VSI_CHNL=4` |
| `enum ice_reset_req` | 598 | `ICE_RESET_PFR`, `ICE_RESET_CORER`, `ICE_RESET_GLOBR`, `ICE_RESET_EMPR` |

#### Structures

**`struct ice_link_status`** (`ice_type.h:344`):
- `topo_media_conflict`, `link_info`, `an_info`, `ext_info`
- `max_frame_size`, `link_speed`, `phy_type_low/high`
- `fec_info`, `pacing`, `module_type[]`

**`struct ice_phy_info`** (`ice_type.h:384`):
- `link_info` (`struct ice_link_status`), `curr_user_phy_cfg`, `curr_user_fec_req`, `curr_user_fc_req`

**`struct ice_hw_common_caps`** (`ice_type.h:412`):
- `valid_functions`, `txq_first_id`, `rxq_first_id`, `msix_vector_first_id`
- `num_txq`, `num_rxq`, `num_msix_vectors`
- `max_mtu`, `rss_table_size`, `rss_table_entry_width`
- `dcb`, `rdma`, `nvm_update_pending_nvm/orom/netlist`
- `max_pf_vsi`, `fd_fltr_guar/best_effort`

**`struct ice_hw_func_caps`** (`ice_type.h:535`):
- `common_cap` (inherits `ice_hw_common_caps`), `num_allocd_vfs`, `vf_base_id`, `guar_num_vsi`

**`struct ice_hw_dev_caps`** (`ice_type.h:543`):
- `common_cap`, `num_vfs_exposed`, `num_vsi_allocd_to_host`, `num_funcs`

**`struct ice_sched_node`** (`ice_type.h:736`):
- `parent`, `children[]`, `num_children`, `sibling`, `tc_num`, `tx_sched_layer`
- `teid`, `vsi_handle`, `info` (scheduling element info from FW)

**`struct ice_port_info`** (`ice_type.h:951`):
- `hw` (back-pointer), `lport`, `sw_id`, `pf_vf_num`
- `phy`, `dflt_tx_vsi_num/rx_vsi_num`
- `sched_node` (root of scheduler tree), `port_state`
- `qos_cfg` (DCB config)

**`struct ice_switch_info`** (`ice_type.h:976`):
- `rule_list[]` per lookup type, recipe table, profile info
- `recp_list[]` — array of `ice_sw_recipe`

**`struct ice_hw`** (`ice_type.h:1069`) — **THE CENTRAL HARDWARE STRUCTURE**:

| Field | Type | Line | Purpose |
|-------|------|------|---------|
| `hw_addr` | `u8 *` | 1070 | Mapped register base address (BAR0) |
| `back` | `void *` | 1071 | Back-pointer to `ice_softc` |
| `port_info` | `struct ice_port_info *` | 1073 | Port information |
| `vendor_id` / `device_id` | `u16` | ~1075 | PCI IDs |
| `subsystem_vendor_id/device_id` | `u16` | ~1077 | Subsystem PCI IDs |
| `revision_id` | `u8` | ~1079 | PCI revision |
| `pf_id` | `u8` | ~1080 | PF number |
| `mac_type` | `enum ice_mac_type` | ~1082 | E810/E830/Generic |
| `bus` | `struct ice_bus_info` | ~1085 | PCI bus info |
| `switch_info` | `struct ice_switch_info *` | ~1095 | Switch/filter management |
| `vsi_ctx[]` | `struct ice_vsi_ctx *[]` | 1108 | Array of VSI contexts |
| `func_caps` | `struct ice_hw_func_caps` | 1113 | Function capabilities |
| `dev_caps` | `struct ice_hw_dev_caps` | 1114 | Device capabilities |
| `adminq` | `struct ice_ctl_q_info` | 1119 | Admin queue |
| `sbq` | `struct ice_ctl_q_info` | 1120 | Sideband queue |
| `mailboxq` | `struct ice_ctl_q_info` | 1121 | Mailbox queue |
| `fw_maj_ver` / `fw_min_ver` / `fw_patch` / `fw_build` | various | 1122-1130 | FW version |
| `api_maj_ver` / `api_min_ver` / `api_patch` | various | ~1126 | AQ API version |
| `fwlog_cfg` | `struct ice_fwlog_cfg` | 1132 | FW logging configuration |
| `nvm` | `struct ice_nvm_info` | ~1100 | NVM information |
| `blk` | `struct ice_blk_info[]` | ~1105 | Flex pipeline block info |

**`struct ice_eth_stats`** (`ice_type.h:1207`):
- Per-VSI: `rx_bytes`, `rx_unicast`, `rx_multicast`, `rx_broadcast`, `rx_discards`, `rx_unknown_protocol`
- `tx_bytes`, `tx_unicast`, `tx_multicast`, `tx_broadcast`, `tx_errors`

**`struct ice_hw_port_stats`** (`ice_type.h:1235`):
- Inherits `ice_eth_stats` + port-level: CRC errors, illegal bytes, link XON/XOFF, MAC errors, undersize/fragments/oversize/jabber, `rx_len_errors`, priority XON/XOFF counts

### 6.2 Admin Queue Commands (`ice_adminq_cmd.h`, 3553 lines)

| Define/Structure | Line | Purpose |
|------------------|------|-------------|
| `ICE_MAX_VSI` | 43 | 768 — max VSI count |
| `struct ice_aqc_add_get_update_free_vsi` | 480 | AQ command params for VSI ops |
| `struct ice_aqc_vsi_props` | 527 | VSI properties (inner VLAN, outer VLAN, switching, security, RSS, scheduling) |
| `struct ice_aq_desc` | 3163 | **32-byte AQ descriptor**: `flags`, `opcode`, `datalen`, `retval`, `cookie`, `params` (union of all cmd structs) |
| AQ flag defines | 3291-3313 | `ICE_AQ_FLAG_*`: DD, CMP, ERR, LB, RD, BUF, SI |
| `enum ice_aq_err` | 3316 | AQ error codes |
| `enum ice_adminq_opc` | 3350 | **ALL AQ opcodes**: GET_VER, DRIVER_VER, Q_SHUTDOWN, GET_EXP_ERR, FW_LOGGING, MANAGE_MAC, GET_PHY_CAPS, SET_PHY_CFG, GET_LINK_STATUS, ADD_VSI, UPDATE_VSI, FREE_VSI, ADD_SW_RULES, UPDATE_SW_RULES, REMOVE_SW_RULES, GET_SW_CFG, ADD_RSS_CFG, SET_RSS_KEY, SET_RSS_LUT, ALLOC_RES, FREE_RES, SET_VLAN_MODE, ADD_TXQS, DIS_TXQS, NVM_READ, NVM_WRITE, LLDP_GET_MIB, LLDP_SET_MIB_CHANGE, SET_MAC_LB, etc. |

### 6.3 Register Definitions (`ice_hw_autogen.h`, 11299 lines)

#### Admin Queue Registers
| Register | Line | Offset | Purpose |
|----------|------|--------|---------|
| `PF_FW_ATQBAL` | 1137 | `0x00080000` | Admin Tx Queue Base Address Low |
| `PF_FW_ATQBAH` | 1134 | `0x00080100` | Admin Tx Queue Base Address High |
| `PF_FW_ATQLEN` | 1145 | `0x00080200` | Admin Tx Queue Length |
| `PF_FW_ATQH` | 1142 | `0x00080300` | Admin Tx Queue Head |
| `PF_FW_ATQT` | 1156 | `0x00080400` | Admin Tx Queue Tail |
| `PF_FW_ARQBAL` | 1112 | `0x00080080` | Admin Rx Queue Base Address Low |
| `PF_FW_ARQBAH` | 1109 | `0x00080180` | Admin Rx Queue Base Address High |
| `PF_FW_ARQLEN` | 1120 | `0x00080280` | Admin Rx Queue Length |
| `PF_FW_ARQH` | 1117 | `0x00080380` | Admin Rx Queue Head |
| `PF_FW_ARQT` | 1131 | `0x00080480` | Admin Rx Queue Tail |

#### Data Path Registers
| Register | Line | Offset | Purpose |
|----------|------|--------|---------|
| `QTX_COMM_DBELL(_DBQM)` | 1036 | `0x002C0000 + (_DBQM * 4)` | Tx queue doorbell (tail) |
| `QTX_COMM_HEAD(_DBQM)` | 1048 | `0x000E0000 + (_DBQM * 4)` | Tx queue head |
| `QRX_TAIL(_QRX)` | 5234 | `0x00290000 + (_QRX * 4)` | Rx queue tail |
| `QRX_CTRL(_QRX)` | 5218 | `0x00120000 + (_QRX * 4)` | Rx queue control (QENA_REQ/STAT) |
| `QRX_CONTEXT(_i, _QRX)` | 5214 | `0x00280000 + (_i * 8192 + _QRX * 4)` | Rx queue context registers |
| `QRXFLXP_CNTXT(_QRX)` | 3175 | `0x00480000 + (_QRX * 4)` | Rx flex descriptor profile context |

#### Interrupt Registers
| Register | Line | Offset | Purpose |
|----------|------|--------|---------|
| `GLINT_DYN_CTL(_INT)` | 4595 | `0x00160000 + (_INT * 4)` | Dynamic interrupt control (enable/disable/ITR) |
| `GLINT_CTL` | 4582 | `0x0016CC54` | Global interrupt control |
| `PFINT_OICR` | 4965 | `0x0016CA00` | Other Interrupt Cause Register (admin events) |
| `PFINT_OICR_ENA` | 5025 | `0x0016C900` | OICR enable mask |
| `PFINT_FW_CTL` | 4932 | `0x0016C800` | FW interrupt control |
| `QINT_RQCTL(_QRX)` | 5044 | `0x00150000 + (_QRX * 4)` | Rx queue interrupt control |
| `QINT_TQCTL(_DBQM)` | 5054 | `0x00140000 + (_DBQM * 4)` | Tx queue interrupt control |

#### Global / Reset Registers
| Register | Line | Offset | Purpose |
|----------|------|--------|---------|
| `PFGEN_CTRL` | 3608 | `0x00091000` | PF General Control (trigger PFR) |
| `GLGEN_RSTAT` | 3555 | `0x000B8188` | Global Reset Status |
| `GLGEN_RTRIG` | 3583 | `0x000B8190` | Global Reset Trigger |
| `GLGEN_STAT` | 3590 | `0x000B612C` | Global Status (used by `ice_flush`) |
| `GLNVM_ULD` | 5843 | `0x000B6008` | NVM Update Load Done (polled during reset) |
| `PF_FUNC_RID` | 6232 | `0x0009E880` | PF Function Requester ID |

### 6.4 Virtchnl Interface (`virtchnl.h`, 2407 lines)

VF ↔ PF communication protocol. Key enums:
- `enum virtchnl_status_code` — success/error codes
- `enum virtchnl_ops` — all VF operation opcodes
- `enum virtchnl_link_speed` — link speed enum

### 6.5 Device IDs (`ice_devids.h`, 138 lines)

All E810/E822/E823/E825/E830/E835 PCI device IDs.

### 6.6 Other Hardware Headers

| File | Lines | Purpose |
|------|-------|-------------|
| `ice_status.h` | 75 | `enum ice_status` — error codes (SUCCESS, ERR_PARAM, ERR_NO_MEMORY, ERR_NOT_READY, etc.) |
| `ice_flex_type.h` | 509 | `struct ice_fv_word`, PTYPE defines, `struct ice_blk_info`, tunnel type enums |
| `ice_protocol_type.h` | 362 | `enum ice_protocol_type`, `enum ice_sw_tunnel_type` |
| `ice_sbq_cmd.h` | 120 | Sideband queue command structures |
| `ice_rss.h` | 96 | RSS fallback stubs, `ICE_DEFAULT_RSS_HASH_CONFIG` defines |
| `ice_drv_info.h` | 271 | Driver version `"1.43.3-k"`, `ice_vendor_info_array[]` PCI device table |
| `ice_common_sysctls.h` | 154 | Global sysctl variables: `ice_enable_irdma`, `ice_enable_tx_fc_filter`, `ice_enable_tx_lldp_filter`, `ice_rdma_max_msix` |

---

## 7. Key Differences from Linux ICE Driver

### 7.1 iflib Framework vs Direct netdev

| Aspect | Linux | FreeBSD |
|--------|-------|---------|
| **Framework** | Direct `net_device_ops` (`ndo_open/stop/start_xmit`) | iflib callbacks (`isc_attach_pre/post`, `ift_txd_encap`, etc.) |
| **Descriptor ring management** | Driver manages rings directly (`ice_ring`) | iflib manages ring memory; driver fills/reads descriptors via callbacks |
| **Tx path** | `ice_xmit_frame()` → `ice_tx_map()` | `ice_ift_txd_encap()` called by iflib per packet batch |
| **Tx doorbell** | `ice_maybe_stop_tx()` + `writel()` | `ice_ift_txd_flush()` — iflib calls after batch |
| **Tx completion** | NAPI `ice_clean_tx_irq()` | `ice_ift_txd_credits_update()` — iflib polls |
| **Rx path** | NAPI `ice_clean_rx_irq()` → `napi_gro_receive()` | `ice_ift_rxd_pkt_get()` called by iflib |
| **Interrupt model** | Driver registers ISR via `request_irq()` | iflib assigns ISR via `ice_if_msix_intr_assign()` |
| **NAPI** | Per-ring NAPI with `napi_schedule()` | No NAPI — iflib uses its own deferred task model |
| **Queue struct** | `struct ice_ring` (unified Tx/Rx) | Separate `struct ice_tx_queue` / `struct ice_rx_queue` |
| **Main struct** | `struct ice_pf` (separate from `ice_hw`) | `struct ice_softc` (embeds `ice_hw` + `ice_vsi` inline) |

### 7.2 OS Abstraction Layer

| Aspect | Linux | FreeBSD |
|--------|-------|---------|
| **Register access** | `readl()`/`writel()` inline in `ice_osdep.h` | Function calls `rd32()`/`wr32()` in `ice_osdep.c` using `bus_space_read/write` |
| **DMA allocation** | `dma_alloc_coherent()` | `bus_dma_tag_create()` + `bus_dmamem_alloc()` + `bus_dmamap_load()` |
| **Locking** | `mutex_lock()`/`spin_lock()` | `mtx_lock()`/`mtx_unlock()` via `struct ice_lock` wrapper |
| **Timers** | `timer_list` + `mod_timer()` | `struct callout` + `callout_reset()` |
| **Delayed work** | `workqueue` + `queue_work()` | iflib admin task via `ice_if_update_admin_status()` |
| **Linked lists** | Linux `list_head` | Compat layer mapping to FreeBSD `SLIST`/`LIST` (`ice_osdep.h:201-305`) |

### 7.3 Resource Manager (FreeBSD-specific)

The `ice_resmgr` (`ice_resmgr.c/h`) is **unique to FreeBSD**. Linux uses ad-hoc allocation.

```
ice_softc
  ├── tx_qmgr     (ice_resmgr) — Tx queue index allocation
  ├── rx_qmgr     (ice_resmgr) — Rx queue index allocation
  ├── dev_imgr    (ice_resmgr) — Device-level MSI-X vector allocation
  └── os_imgr     (ice_resmgr) — OS-level interrupt resource allocation
```

Each resource manager uses a `bitstr_t` bitmap to track free/used resources.
Supports both contiguous and scattered allocation via `ice_resmgr_assign_contiguous()` and `ice_resmgr_assign_scattered()`.

### 7.4 Embedded vs Pointer-based VSI

- **Linux**: `ice_pf` has `struct ice_vsi **vsi` — array of pointers, all dynamically allocated
- **FreeBSD**: `ice_softc` embeds `struct ice_vsi pf_vsi` directly (no allocation needed for PF VSI) + has `struct ice_vsi **all_vsi` for additional VSIs

### 7.5 DCB Queue Selection

FreeBSD has an explicit `ice_ift_queue_select()` (`ice_iflib_txrx.c:559`) callback that maps packets to TC-aware queues based on VLAN PCP priority. Linux handles this via TC framework / mqprio.

### 7.6 Mirror Interface

FreeBSD implements mirror interfaces as a subdevice with its own iflib shared context (`ice_subif_sctx`), device methods (`ice_subif_methods`), and full set of iflib callbacks. This is a FreeBSD-specific feature not present in the Linux driver's mainline code.

### 7.7 Descriptor Writeback Tracking

FreeBSD uses a dedicated `tx_rsq[]` array (`ice_tx_queue.tx_rsq`, line 164) with producer/consumer indices (`tx_rs_pidx`, `tx_rs_cidx`) to track which descriptors have the RS (Report Status) bit set. This is an iflib-specific optimization — Linux uses a different completion model based on cleaning up to the hardware head pointer.

---

## Appendix: File Index

| File | Lines | Category |
|------|-------|----------|
| `if_ice_iflib.c` | 4626 | Driver Framework |
| `ice_iflib.h` | 358 | Driver Structures |
| `ice_lib.c` | 12082 | Driver Library |
| `ice_lib.h` | 1034 | Driver Library Headers |
| `ice_features.h` | 102 | Feature Detection |
| `ice_drv_info.h` | 271 | Driver/Device Info |
| `ice_common_sysctls.h` | 154 | Sysctl Globals |
| `ice_iflib_txrx.c` | 750 | Data Path |
| `ice_iflib_recovery_txrx.c` | 187 | Data Path (Recovery) |
| `ice_common_txrx.h` | 423 | Data Path Helpers |
| `ice_lan_tx_rx.h` | ~1686 | Descriptor Formats |
| `ice_osdep.c` | 444 | OS Abstraction |
| `ice_osdep.h` | 524 | OS Abstraction |
| `ice_resmgr.c` | 227 | Resource Manager |
| `ice_resmgr.h` | 110 | Resource Manager |
| `ice_bitops.h` | 539 | Bit Operations |
| `ice_alloc.h` | 49 | Memory Types |
| `ice_defs.h` | 70 | Basic Defines |
| `ice_rdma.c` | 932 | RDMA |
| `ice_rdma.h` | 383 | RDMA |
| `ice_rdma_internal.h` | 120 | RDMA Internals |
| `irdma_di_if.m` | 101 | RDMA KObj (ICE→RDMA) |
| `irdma_if.m` | 109 | RDMA KObj (RDMA→ICE) |
| `ice_iov.c` | 1856 | SR-IOV |
| `ice_iov.h` | 125 | SR-IOV |
| `ice_fwlog.c` | 506 | FW Logging (shared) |
| `ice_fwlog.h` | 90 | FW Logging (shared) |
| `ice_fw_logging.c` | 427 | FW Logging (FreeBSD) |
| `ice_strings.c` | 1186 | String Helpers |
| `ice_common.c` | 6934 | Common/HW Init |
| `ice_common.h` | 383 | Common Declarations |
| `ice_controlq.c` | 1331 | Control Queue |
| `ice_controlq.h` | 140 | Control Queue |
| `ice_switch.c` | ~5000 | Switch/Filtering |
| `ice_switch.h` | 581 | Switch/Filtering |
| `ice_sched.c` | ~2500 | Scheduler |
| `ice_sched.h` | 293 | Scheduler |
| `ice_flow.c` | ~2000 | Flow/RSS |
| `ice_flow.h` | 354 | Flow/RSS |
| `ice_nvm.c` | ~1800 | NVM |
| `ice_nvm.h` | 162 | NVM |
| `ice_flex_pipe.c` | ~2100 | Flex Pipeline |
| `ice_flex_pipe.h` | 107 | Flex Pipeline |
| `ice_dcb.c` | ~1800 | DCB |
| `ice_dcb.h` | 278 | DCB |
| `ice_vlan_mode.c` | ~350 | VLAN Mode |
| `ice_vlan_mode.h` | 43 | VLAN Mode |
| `ice_ddp_common.c` | 2551 | DDP Package |
| `ice_ddp_common.h` | 482 | DDP Package |
| `ice_vf_mbx.c` | 471 | VF Mailbox |
| `ice_vf_mbx.h` | 67 | VF Mailbox |
| `ice_type.h` | 1485 | HW Type Definitions |
| `ice_adminq_cmd.h` | 3553 | AQ Commands |
| `ice_hw_autogen.h` | 11299 | Register Definitions |
| `virtchnl.h` | 2407 | Virtchnl Protocol |
| `ice_devids.h` | 138 | Device IDs |
| `ice_status.h` | 75 | Status Codes |
| `ice_flex_type.h` | 509 | Flex Types |
| `ice_protocol_type.h` | 362 | Protocol Types |
| `ice_sbq_cmd.h` | 120 | Sideband Queue |
| `ice_rss.h` | 96 | RSS Fallback |
