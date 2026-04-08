# Intel ICE Driver: Complete Device Initialization Sequence Analysis

**Purpose**: Inform building a userspace network driver by documenting the exact
control flow from initial device probe to a fully operational device.

**Source**: Linux upstream ICE driver at `code_refs/ice/`

---

## Table of Contents

1. [Key Data Structures](#1-key-data-structures)
2. [Top-Level Probe Flow](#2-top-level-probe-flow)
3. [Hardware Reset Sequence](#3-hardware-reset-sequence)
4. [Admin Queue Initialization](#4-admin-queue-initialization)
5. [AQ Command Submission Mechanics](#5-aq-command-submission-mechanics)
6. [Firmware Version Negotiation](#6-firmware-version-negotiation)
7. [NVM Initialization](#7-nvm-initialization)
8. [Capability Discovery](#8-capability-discovery)
9. [MAC Address Reading](#9-mac-address-reading)
10. [Switch Configuration](#10-switch-configuration)
11. [VSI Setup](#11-vsi-setup)
12. [Interrupt Scheme](#12-interrupt-scheme)
13. [Link Setup](#13-link-setup)
14. [Network Device Registration](#14-network-device-registration)
15. [Complete Init Call Graph](#15-complete-init-call-graph)
16. [Register Reference](#16-register-reference)
17. [AQ Opcode Reference](#17-aq-opcode-reference)
18. [Timing Requirements Summary](#18-timing-requirements-summary)

---

## 1. Key Data Structures

### `struct ice_hw` — Hardware Abstraction (`ice_type.h:891`)

The core hardware state. A userspace driver must replicate at minimum:

```
hw_addr          — BAR0 MMIO base address (u8 __iomem *)
device_id        — PCI device ID
vendor_id        — PCI vendor ID (0x8086)
subsystem_*      — PCI subsystem IDs
revision_id      — PCI revision
pf_id            — Physical Function ID (from PF_FUNC_RID register)
mac_type         — Enum: E810, E825, E830, GENERIC (determines register layout)
adminq           — Admin Queue state (struct ice_ctl_q_info)
sbq              — Sideband Queue state
mailboxq         — Mailbox Queue state
port_info        — Port config, MAC addresses, link info, PHY info
dev_caps         — Device-wide capabilities (from FW)
func_caps        — Function-specific capabilities (from FW)
switch_info      — Switch filter lists
api_maj_ver/min  — FW API version
fw_maj_ver/min   — FW version
flash            — NVM flash info
itr_gran         — ITR granularity (2 or 4 us, depends on link speed)
intrl_gran       — INTRL granularity (4 or 8 us)
```

### `struct ice_pf` — PF Driver State (`ice.h:556`)

The top-level driver structure. Key fields:

```
pdev             — PCI device
hw               — Embedded ice_hw struct (ice.h:631)
vsi              — Array of VSI pointers (ice.h:573)
first_sw         — First switch created by firmware
msix             — MSIX vector accounting (cur/min/max/total/rest)
irq_tracker      — Tracks allocated IRQ vectors
avail_txqs       — Bitmap of available TX queues
avail_rxqs       — Bitmap of available RX queues
state            — PF state bitmap (reset in progress, etc.)
flags            — Feature flags (RDMA, RSS, SRIOV, DCB, FD, etc.)
```

### `struct ice_vsi` — Virtual Station Interface (`ice.h:334`)

Represents a virtual network interface. Key fields:

```
netdev           — Associated net_device
rx_rings         — Array of RX ring pointers
tx_rings         — Array of TX ring pointers
q_vectors        — Array of interrupt q_vector pointers
vsi_num          — HW (absolute) VSI index
idx              — Software index in pf->vsi[]
num_q_vectors    — Number of interrupt vectors
alloc_txq/rxq    — Allocated TX/RX queues
num_txq/rxq      — Used TX/RX queues
rss_table_size   — HW RSS table size
info             — VSI properties (from AQ, struct ice_aqc_vsi_props)
port_info        — Back pointer to port_info
type             — VSI type (PF, VF, VMDQ2, etc.)
```

---

## 2. Top-Level Probe Flow

**Entry point**: `ice_probe()` — `ice_main.c:5222`

```
ice_probe(pdev, ent)                               ice_main.c:5222
│
├─ 1. PCI Setup                                    ice_main.c:5231-5261
│  ├─ Check if kdump kernel (limit functionality)   :5231
│  ├─ pcim_enable_device(pdev)                      :5237
│  ├─ pcim_iomap_regions(pdev, BIT(0), ...)         :5247  [Map BAR0]
│  └─ pci_set_master(pdev)                          :5261
│
├─ 2. Allocate PF struct                            :5263
│  └─ ice_allocate_pf(pdev)
│      └─ devlink_alloc() → devm_kasprintf()
│
├─ 3. DMA Configuration                            :5271
│  └─ dma_set_mask_and_coherent(dev, DMA_BIT_MASK(64))
│     └─ Falls back to DMA_BIT_MASK(32) on failure
│
├─ 4. Populate ice_hw struct                        :5284-5297
│  ├─ hw->hw_addr = BAR0 iomap                     :5291
│  ├─ hw->vendor_id = pdev->vendor                  :5284
│  ├─ hw->device_id = pdev->device                  :5285
│  ├─ hw->revision_id = pdev->revision              :5288
│  ├─ hw->subsystem_vendor_id                       :5286
│  ├─ hw->subsystem_device_id                       :5287
│  ├─ hw->bus.device = PCI_SLOT(pdev->devfn)        :5289
│  ├─ hw->bus.func = PCI_FUNC(pdev->devfn)          :5290
│  └─ ice_set_ctrlq_len(hw)                         :5297
│
├─ 5. Recovery Mode Check                           :5306
│  ├─ ice_is_recovery_mode(hw)                       ice_lib.c:1719
│  │   └─ Reads GL_MNG_FWSM register, checks RECOVERY_M bit
│  └─ If recovery → ice_probe_recovery_mode(pf)     :5308
│
├─ 6. ice_init_hw(hw)                               :5309  ← THE BIG ONE
│  └─ [See Section 2.1 below]
│
├─ 7. ice_adapter_get(pf)                           :5315
│
├─ 8. ice_init_dev(pf)                              :5322
│  └─ [See Section 2.2 below]
│
├─ 9. ice_init(pf)                                  :5326
│  └─ [See Section 2.3 below]
│
├─10. ice_load(pf)                                  :5331
│  └─ [See Section 2.4 below]
│
└─11. ice_init_devlink(pf)                          :5335
```

### 2.1. `ice_init_hw()` — `ice_common.c:1022`

The core hardware initialization function. Must be replicated in a userspace driver.

```
ice_init_hw(hw)                                     ice_common.c:1022
│
├─ ice_set_mac_type(hw)                             :1030  → ice_common.c:53
│  └─ Maps device_id → mac_type:
│     ├─ 0x1888..0x188B, etc. → ICE_MAC_E810
│     ├─ 0x579C..0x579D       → ICE_MAC_E825
│     ├─ 0x57A0..0x57A4       → ICE_MAC_E830
│     └─ default              → ICE_MAC_GENERIC
│
├─ Read PF ID                                       :1034
│  └─ hw->pf_id = FIELD_GET(PF_FUNC_RID_FUNC_NUM_M, rd32(hw, PF_FUNC_RID))
│
├─ ice_reset(hw, ICE_RESET_PFR)                     :1036
│  └─ [See Section 3]
│
├─ ice_get_itr_intrl_gran(hw)                       :1040
│  └─ Reads GL_PWR_MODE_CTL register
│     ├─ If max_agg_bw > ICE_MAX_AGG_BW_25G → itr_gran=2, intrl_gran=4
│     └─ Else → itr_gran=4, intrl_gran=8
│
├─ ice_create_all_ctrlq(hw)                         :1042
│  └─ [See Section 4]
│
├─ __fwlog_init(hw)                                 :1046
│
├─ ice_clear_pf_cfg(hw)                             :1051
│  └─ AQ command ice_aqc_opc_clear_pf_cfg
│     Clears PF configuration in FW to prepare for re-init
│
├─ Enable Flow Director                              :1056
│  └─ wr32(hw, PFQF_FD_ENA, PFQF_FD_ENA_FD_ENA_M)
│
├─ ice_clear_pxe_mode(hw)                           :1059
│  └─ AQ opcode ice_aqc_opc_clear_pxe_mode (takes over from PXE boot)
│
├─ ice_init_nvm(hw)                                 :1061
│  └─ [See Section 7]
│
├─ ice_get_caps(hw)                                 :1065
│  └─ [See Section 8]
│
├─ Allocate port_info                                :1069-1082
│  ├─ hw->port_info = kzalloc(sizeof(*hw->port_info))
│  └─ Set port_info->hw = hw, port_info->lport = hw->port_info->lport
│
├─ ice_get_initial_sw_cfg(hw)                       :1083
│  └─ [See Section 10]
│
├─ ice_sched_query_res_alloc(hw)                    :1093
│  └─ AQ query for TX scheduler resources
│     Gets layer_info, num_tx_sched_layers, max_children per layer
│
├─ ice_sched_init_port(hw->port_info)               :1101
│  └─ Queries default scheduling tree topology from FW
│     Builds initial scheduler tree for the port
│
├─ ice_aq_get_phy_caps(port_info, ...)              :1112
│  └─ AQ opcode 0x0600, gets PHY capabilities
│     Report mode: ICE_AQC_REPORT_TOPO_CAP_NO_MEDIA
│
├─ ice_aq_get_link_info(port_info, true, ...)       :1120
│  └─ Gets initial link status with Link Status Event (LSE) enabled
│
├─ ice_init_fltr_mgmt_struct(hw)                    :1135
│  └─ Allocates and initializes filter management structures
│     (recipe list, rule list heads)
│
├─ ice_aq_manage_mac_read(hw, ...)                  :1149
│  └─ [See Section 9]
│
├─ ice_aq_set_mac_cfg(hw, max_frame_size)           :1154
│  └─ AQ command to set max frame size in FW
│
├─ ice_alloc_fd_res_cntr(hw, &hw->fd_ctr_base)     :1158
│  └─ Allocate flow director counter resource
│
├─ ice_init_hw_tbls(hw)                             :1161
│  └─ Initialize HW block tables (for flexible pipeline)
│
└─ Wait for C827 PHY FW (if applicable)             :1174-1180
   └─ For cards with C827 PHY (E810):
      ├─ Reads GLGEN_SWITCH_MODE_CONFIG, checks if C827 present
      └─ Waits up to 30 seconds for PHY FW to load
```

### 2.2. `ice_init_dev()` — `ice_main.c:4988`

Post-HW-init device setup:

```
ice_init_dev(pf)                                    ice_main.c:4988
│
├─ ice_init_feature_support(pf)                     :4996
│
├─ ice_set_pf_caps(pf)                              :4998  → ice_main.c:4085
│  ├─ Copies func_caps → PF fields:
│  │  ├─ num_alloc_vsi from func_caps                :4092
│  │  ├─ ctrl_vsi_idx = ICE_NO_VSI                   :4090
│  │  ├─ max_pf_txqs from func_caps.common_cap.num_txq  :4100
│  │  ├─ max_pf_rxqs from func_caps.common_cap.num_rxq  :4101
│  │  ├─ num_lan_msix (vectors minus 1 for OICR)        :4103
│  │  └─ num_rdma_msix (based on RDMA capability)       :4115
│  └─ Log available resources
│
├─ ice_init_interrupt_scheme(pf)                    :4767(via ice_init_dev)
│  └─ [See Section 12]
│
├─ ice_init_pf(pf)                                  :5009(context) → ice_main.c:4126
│  ├─ Setup service timer (periodic maintenance)     :4133-4136
│  ├─ Setup service task work queue                  :4138
│  ├─ mutex_init() for avail_q, sw, tc, adev, lag   :4140-4144
│  └─ Initialize AQ wait list + wait queue           :4146-4148
│
└─ ice_alloc_vsis(pf)                               within ice_init_dev
```

### 2.3. `ice_init()` — `ice_main.c:5120`

PF software structures and switch initialization:

```
ice_init(pf)                                        ice_main.c:5120
│
├─ ice_init_pf_sw(pf)                               :5126 → ice_main.c:4893
│  ├─ Allocate avail_txqs bitmap                     :4900
│  ├─ Allocate avail_rxqs bitmap                     :4907
│  ├─ ice_add_mac_to_list(pf, &mac_list, mac, SMALL)  :4913 [Add permanent MAC]
│  ├─ ice_vsi_setup(pf, params)                      :4920 [Create PF VSI]
│  │  └─ [See Section 11]
│  ├─ ice_fltr_add_mac_list(vsi, &mac_list)          :4937 [Add MAC filter to switch]
│  └─ ice_cfg_netdev(vsi)                            within init path
│
├─ ice_init_link(pf)                                 :5131 → ice_main.c:4859
│  └─ [See Section 13]
│
├─ ice_send_version(pf)                              :5138
│  └─ AQ opcode ice_aqc_opc_driver_ver
│     Sends driver name + version string to FW
│
└─ ice_verify_cacheline_size(pf)                     :5143
   └─ Reads GLPCI_CNF2 register, warns if cacheline != 64B
```

### 2.4. `ice_load()` — `ice_main.c:5060`

Final bringup — netdev, NAPI, features:

```
ice_load(pf)                                        ice_main.c:5060
│
├─ ice_cfg_netdev(vsi)                               :5073
│  └─ Creates/configures net_device:
│     Sets MTU, features (checksums, TSO, VLAN), MAC addr
│
├─ ice_init_mac_fltr(pf)                             :5079
│  └─ Adds default MAC filter (permanent MAC) via switch rules
│
├─ ice_devlink_create_pf_port(pf)                    :5085
│  └─ Creates devlink port representation
│
├─ ice_register_netdev(vsi)                          :5091
│  └─ register_netdev(netdev)
│
├─ ice_napi_add(vsi)                                 :5097
│  └─ For each q_vector: netif_napi_add()
│
├─ ice_init_rdma(pf)                                 :5103
│  └─ Initialize RDMA/RoCE auxiliary device if capable
│
└─ ice_init_features(pf)                             :5109
   └─ PTP, GNSS, DPLL, etc.
```

---

## 3. Hardware Reset Sequence

### 3.1. `ice_reset()` — `ice_common.c:1351`

Dispatcher for different reset types:

```c
// ice_common.c:1351
ice_reset(hw, ICE_RESET_PFR)   → ice_pf_reset(hw)     // PF reset
ice_reset(hw, ICE_RESET_CORER) → wr32(GLGEN_RTRIG, CORER_M)  // Core reset
ice_reset(hw, ICE_RESET_GLOBR) → wr32(GLGEN_RTRIG, GLOBR_M)  // Global reset
```

### 3.2. `ice_pf_reset()` — `ice_common.c:1295`

The PF-level reset used during probe:

```
ice_pf_reset(hw)                                    ice_common.c:1295
│
├─ Step 1: Check if global reset already in progress
│  ├─ Read GLGEN_RSTAT register                      :1305
│  │  └─ Check GLGEN_RSTAT_DEVSTATE_M for device active state
│  ├─ Read GLNVM_ULD register                        :1308
│  │  └─ Check for reset-done bits
│  └─ If either NOT ready → call ice_check_reset()   :1312
│     └─ [See Section 3.3]
│
├─ Step 2: Disable MailboxQ before PFR               :1316
│  └─ wr32(hw, PF_MBX_ATQLEN, 0)
│  └─ wr32(hw, PF_MBX_ARQLEN, 0)
│
├─ Step 3: Trigger PF Reset                          :1320
│  └─ wr32(hw, PFGEN_CTRL, PFGEN_CTRL_PFSWR_M)
│
├─ Step 4: Poll for reset completion                 :1327
│  ├─ Loop up to (ICE_GLOBAL_CFG_LOCK_TIMEOUT + ICE_PF_RESET_WAIT_COUNT) iterations
│  ├─ Each iteration: usleep_range(1000, 2000)  [1ms delay]
│  ├─ Read PFGEN_CTRL register
│  └─ Check that PFGEN_CTRL_PFSWR_M bit is cleared (reset done)
│
└─ Step 5: Verify device is active after reset       :1344
   └─ Read GLGEN_RSTAT, check DEVSTATE == active
```

### 3.3. `ice_check_reset()` — `ice_common.c:1235`

Waits for an in-progress global/core/POR reset to complete:

```
ice_check_reset(hw)                                 ice_common.c:1235
│
├─ Phase 1: Wait for device to become active         :1245
│  ├─ Read GLGEN_RSTCTL register
│  │  └─ Extract grst_delay = GRSTDEL field (in 100ms units) + 10 extra
│  ├─ Poll GLGEN_RSTAT for device active state
│  │  └─ Each iteration: msleep(100)  [100ms delay]
│  │  └─ Max iterations: grst_delay
│  └─ Check GLGEN_RSTAT_DEVSTATE_M == device active
│
├─ Phase 2: Wait for NVM/FW subsystems to complete   :1266
│  ├─ Poll GLNVM_ULD register
│  │  └─ Wait for all ICE_RESET_DONE_MASK bits to be set:
│  │     ├─ PCIER_DONE_M   — PCIe reset done
│  │     ├─ PCIER_DONE_1_M — PCIe reset done (additional)
│  │     ├─ CORER_DONE_M   — Core reset done
│  │     ├─ GLOBR_DONE_M   — Global reset done
│  │     └─ POR_DONE_M     — Power-on reset done
│  │  └─ Each iteration: msleep(10)  [10ms delay]
│  │  └─ Max iterations: 300  (total ~3 seconds)
│  └─ Timeout → return error
│
└─ Return success when both phases complete
```

### 3.4. Reset Timing Summary

| Phase | Register | Condition | Delay | Max Wait |
|-------|----------|-----------|-------|----------|
| Global reset trigger | `GLGEN_RTRIG` | Write CORER_M or GLOBR_M | — | — |
| PF reset trigger | `PFGEN_CTRL` | Write PFSWR_M | — | — |
| PF reset poll | `PFGEN_CTRL` | PFSWR_M cleared | 1ms | ~variable |
| Global reset poll | `GLGEN_RSTAT` | DEVSTATE == active | 100ms | GRSTDEL×100ms |
| NVM/FW ready poll | `GLNVM_ULD` | RESET_DONE_MASK set | 10ms | 3 seconds |

---

## 4. Admin Queue Initialization

The Admin Queue (AQ) is the primary communication channel between driver and firmware.
It consists of a **Send Queue (ATQ)** for commands and a **Receive Queue (ARQ)** for
asynchronous events from FW.

### 4.1. Queue Length Configuration

`ice_set_ctrlq_len()` — `ice_main.c:46`

```
Admin Queue:  num_sq_entries = 192, num_rq_entries = 192
              sq_buf_size = 4096, rq_buf_size = 4096
Mailbox Queue: num_sq_entries = 64, num_rq_entries = 512
              sq_buf_size = 4096, rq_buf_size = 4096
Sideband Queue: num_sq_entries = 64, num_rq_entries = 512
               sq_buf_size = 4096, rq_buf_size = 4096
```

### 4.2. Creation Flow

```
ice_create_all_ctrlq(hw)                            ice_controlq.c:808
│
├─ Initialize locks for each queue
│  ├─ mutex_init(&hw->adminq.sq_lock)
│  ├─ mutex_init(&hw->adminq.rq_lock)
│  ├─ (same for sbq and mailboxq)
│
└─ ice_init_all_ctrlq(hw)                           ice_controlq.c:745
   │
   ├─ Admin Queue init (with retry)                  :756
   │  ├─ Retry loop: up to ICE_AQ_MAX_RETRIES=10
   │  │  └─ Delay between retries: msleep(100)
   │  ├─ ice_init_ctrlq(hw, ICE_CTL_Q_ADMIN)        :760
   │  │  └─ [See 4.3 below]
   │  └─ ice_init_check_adminq(hw)                   :766
   │     └─ [See 4.4 below]
   │
   ├─ Sideband Queue init (if supported)             :785
   │  └─ ice_init_ctrlq(hw, ICE_CTL_Q_SB)
   │
   └─ Mailbox Queue init                             :793
      └─ ice_init_ctrlq(hw, ICE_CTL_Q_MAILBOX)
```

### 4.3. Per-Queue Initialization

`ice_init_ctrlq()` — `ice_controlq.c:606`

```
ice_init_ctrlq(hw, q_type)                          ice_controlq.c:606
│
├─ Set queue type and ID                             :616
│  └─ cq->qtype = q_type
│
├─ ice_adminq_init_regs(hw)                          ice_controlq.c:109
│  └─ Programs register address offsets into cq struct:
│     ├─ Send Queue (ATQ):
│     │  ├─ cq->sq.head      = PF_FW_ATQH
│     │  ├─ cq->sq.tail      = PF_FW_ATQT
│     │  ├─ cq->sq.len       = PF_FW_ATQLEN
│     │  ├─ cq->sq.bah       = PF_FW_ATQBAH
│     │  ├─ cq->sq.bal       = PF_FW_ATQBAL
│     │  ├─ cq->sq.len_mask  = PF_FW_ATQLEN_ATQLEN_M
│     │  ├─ cq->sq.len_ena_mask = PF_FW_ATQLEN_ATQENABLE_M
│     │  └─ cq->sq.len_crit_mask = PF_FW_ATQLEN_ATQCRIT_M
│     └─ Receive Queue (ARQ):
│        ├─ cq->rq.head      = PF_FW_ARQH
│        ├─ cq->rq.tail      = PF_FW_ARQT
│        ├─ cq->rq.len       = PF_FW_ARQLEN
│        ├─ cq->rq.bah       = PF_FW_ARQBAH
│        ├─ cq->rq.bal       = PF_FW_ARQBAL
│        ├─ cq->rq.len_mask  = PF_FW_ARQLEN_ARQLEN_M
│        ├─ cq->rq.len_ena_mask = PF_FW_ARQLEN_ARQENABLE_M
│        ├─ cq->rq.head_mask = PF_FW_ARQH_ARQH_M
│        └─ cq->rq.len_crit_mask = PF_FW_ARQLEN_ARQCRIT_M
│
├─ ice_init_sq(hw, cq)                              ice_controlq.c:355
│  └─ ice_init_queue(hw, cq, true)                   :331
│     ├─ ice_alloc_ctrlq_sq_ring(hw, cq)             :282
│     │  └─ Allocate descriptor ring via dmam_alloc_coherent()
│     │     Size: cq->num_sq_entries * sizeof(struct libie_aq_desc)
│     │     Returns: cq->sq.desc_buf.va (virtual) + .pa (physical)
│     │
│     ├─ ice_alloc_sq_bufs(hw, cq)                   :308
│     │  └─ For each entry: allocate DMA buffer
│     │     Size: cq->sq_buf_size (4096 bytes)
│     │     Stores in cq->sq.r.sq_bi[i].va/.pa
│     │
│     └─ ice_cfg_sq_regs(hw, cq)                     :337
│        └─ ice_cfg_cq_regs(hw, &cq->sq, ...)        ice_controlq.c:262
│           ├─ wr32(hw, cq->sq.head, 0)              [Clear head]
│           ├─ wr32(hw, cq->sq.tail, 0)              [Clear tail]
│           ├─ wr32(hw, cq->sq.len, count | ena_mask) [Set length + enable]
│           ├─ wr32(hw, cq->sq.bal, lower_32_bits(pa)) [Base addr low]
│           ├─ wr32(hw, cq->sq.bah, upper_32_bits(pa)) [Base addr high]
│           └─ Verify: rd32(hw, cq->sq.bal) == lower_32_bits(pa)
│
└─ ice_init_rq(hw, cq)                              ice_controlq.c:361
   └─ ice_init_queue(hw, cq, false)                  :331
      ├─ ice_alloc_ctrlq_rq_ring(hw, cq)             :295
      │  └─ Same as SQ ring allocation but for receive
      │
      ├─ ice_alloc_rq_bufs(hw, cq)                   :318
      │  └─ For each entry:
      │     ├─ Allocate DMA buffer (cq->rq_buf_size)
      │     ├─ Set descriptor flags: BUF (and LB if buf > 512)
      │     ├─ Set descriptor datalen = buf_size
      │     └─ Set descriptor addr_high/addr_low = DMA physical address
      │
      └─ ice_cfg_rq_regs(hw, cq)                     :341
         ├─ Same register programming as SQ (head, tail, len, bal, bah)
         └─ Additionally: wr32(hw, cq->rq.tail, cq->num_rq_entries - 1)
            [Prime the RQ by pointing tail to last entry]
```

### 4.4. Admin Queue Validation

`ice_init_check_adminq()` — `ice_controlq.c:570`

```
ice_init_check_adminq(hw)                           ice_controlq.c:570
│
├─ ice_aq_get_fw_ver(hw)                             :579
│  └─ [See Section 6]
│
├─ ice_aq_ver_check(hw)                              :584
│  └─ [See Section 6]
│
└─ If version check fails → ice_shutdown_ctrlq(hw, ICE_CTL_Q_ADMIN)
```

### 4.5. Register Programming Summary for AQ Init

For the Admin Queue (ATQ = Send, ARQ = Receive):

**Send Queue (ATQ) setup sequence:**
1. `wr32(PF_FW_ATQH, 0)` — Clear head
2. `wr32(PF_FW_ATQT, 0)` — Clear tail
3. `wr32(PF_FW_ATQLEN, num_entries | ATQENABLE_M)` — Set length + enable
4. `wr32(PF_FW_ATQBAL, lower_32(dma_addr))` — Base address low 32 bits
5. `wr32(PF_FW_ATQBAH, upper_32(dma_addr))` — Base address high 32 bits
6. Verify: `rd32(PF_FW_ATQBAL) == lower_32(dma_addr)` — Readback check

**Receive Queue (ARQ) setup sequence:**
1. `wr32(PF_FW_ARQH, 0)` — Clear head
2. `wr32(PF_FW_ARQT, 0)` — Clear tail (temporarily)
3. `wr32(PF_FW_ARQLEN, num_entries | ARQENABLE_M)` — Set length + enable
4. `wr32(PF_FW_ARQBAL, lower_32(dma_addr))` — Base address low 32 bits
5. `wr32(PF_FW_ARQBAH, upper_32(dma_addr))` — Base address high 32 bits
6. Verify: `rd32(PF_FW_ARQBAL) == lower_32(dma_addr)` — Readback check
7. `wr32(PF_FW_ARQT, num_entries - 1)` — Prime tail to last descriptor

---

## 5. AQ Command Submission Mechanics

### 5.1. `ice_sq_send_cmd()` — `ice_controlq.c:994`

This is how every AQ command gets sent. Critical for userspace driver:

```
ice_sq_send_cmd(hw, cq, desc, buf, buf_size, cd)    ice_controlq.c:994
│
├─ Guard: if hw->reset_ongoing → return -EBUSY       :1007
│
├─ mutex_lock(&cq->sq_lock)                           :1009
│
├─ Validate: cq->sq.count != 0 (queue initialized)   :1013
│
├─ Set buffer flags in descriptor if buf != NULL       :1024
│  ├─ desc->flags |= LIBIE_AQ_FLAG_BUF
│  └─ If buf_size > 512: desc->flags |= LIBIE_AQ_FLAG_LB
│
├─ Overflow check: rd32(cq->sq.head) < count          :1037
│
├─ ice_clean_sq(hw, cq) to reclaim completed descs    :1050
│  └─ Walks from next_to_clean to head, zeroing descriptors
│  └─ Returns number of free descriptors
│  └─ If 0 free → return -ENOSPC
│
├─ Copy descriptor to ring position                    :1060
│  └─ desc_on_ring = ring[next_to_use]
│  └─ memcpy(desc_on_ring, desc, sizeof)
│
├─ For indirect commands (buf != NULL):                :1063
│  ├─ Copy user buffer → pre-allocated DMA buffer
│  ├─ Set desc_on_ring->datalen = buf_size
│  └─ Set desc_on_ring->addr_high/low = DMA buffer physical address
│
├─ Advance tail and notify HW:                         :1083
│  ├─ cq->sq.next_to_use++  (wrap at count)
│  ├─ wr32(hw, cq->sq.tail, cq->sq.next_to_use)
│  └─ ice_flush(hw)  [read to ensure write is posted]
│
├─ Poll for completion via ice_sq_done():              :1092
│  └─ ice_sq_done(hw, cq)                              ice_controlq.c:967
│     ├─ udelay(5)  [5μs initial delay]
│     └─ rd32_poll_timeout(cq->sq.head, head == next_to_use,
│                          20μs interval, ICE_CTL_Q_SQ_CMD_TIMEOUT)
│
├─ On completion:                                      :1093-1118
│  ├─ Copy descriptor back from ring (writeback data)
│  ├─ Copy response buffer back from DMA buffer
│  ├─ Check desc->retval for errors
│  └─ Store last status in cq->sq_last_status
│
├─ On timeout:                                         :1130
│  ├─ Check cq->rq.len and cq->sq.len for critical error bits
│  └─ Return -EIO
│
└─ mutex_unlock(&cq->sq_lock)                          :1142
```

### 5.2. AQ Descriptor Format

Each AQ descriptor is `struct libie_aq_desc` (32 bytes):

```
Offset  Size  Field
0x00    2     flags     — Command flags (BUF, LB, RD, SI, EI, DD, CMP, ERR)
0x02    2     opcode    — Command opcode
0x04    2     datalen   — Data buffer length
0x06    2     retval    — Return value / error code
0x08    4     cookie_high — Cookie for matching responses
0x0C    4     cookie_low
0x10    4     param0    — Command-specific parameter 0 (or addr_high for indirect)
0x14    4     param1    — Command-specific parameter 1 (or addr_low for indirect)
0x18    4     addr_high — DMA buffer address high 32 bits
0x1C    4     addr_low  — DMA buffer address low 32 bits
```

Key flags:
- `LIBIE_AQ_FLAG_DD` (0x0001) — Descriptor Done
- `LIBIE_AQ_FLAG_CMP` (0x0002) — Command Complete
- `LIBIE_AQ_FLAG_ERR` (0x0004) — Error
- `LIBIE_AQ_FLAG_RD` (0x0400) — Data in descriptor is a command (read)
- `LIBIE_AQ_FLAG_BUF` (0x1000) — Buffer present
- `LIBIE_AQ_FLAG_LB` (0x2000) — Large buffer (> 512 bytes)
- `LIBIE_AQ_FLAG_SI` (0x4000) — Suppress Interrupt (set on most commands)

### 5.3. Receive Queue Processing

`ice_clean_rq_elem()` — `ice_controlq.c:1172`

For receiving async events from FW:

```
ice_clean_rq_elem(hw, cq, event, pending)            ice_controlq.c:1172
│
├─ mutex_lock(&cq->rq_lock)
│
├─ Read ntu = rd32(cq->rq.head) & head_mask          :1199
│  └─ ntu = next FW write position
│
├─ If ntu == ntc (next_to_clean): nothing to do        :1201
│
├─ Read descriptor at ring[ntc]                        :1208
│  ├─ Check flags for ERR
│  ├─ Copy descriptor → event->desc
│  └─ Copy DMA buffer → event->msg_buf (up to msg_len)
│
├─ Re-arm descriptor for reuse:                        :1231
│  ├─ Zero descriptor
│  ├─ Set flags = BUF (and LB if large)
│  ├─ Set datalen = buffer size
│  └─ Set addr = DMA buffer physical address
│
├─ wr32(cq->rq.tail, ntc)                             :1242
│  └─ Advance tail to return descriptor to HW
│
├─ Advance ntc (wrap at count)                         :1244
│
└─ Calculate *pending = remaining messages              :1254
```

---

## 6. Firmware Version Negotiation

### 6.1. `ice_aq_get_fw_ver()` — `ice_common.c:1988`

```
ice_aq_get_fw_ver(hw)                               ice_common.c:1988
│
├─ Send AQ command: opcode = 0x0001 (ice_aqc_opc_get_ver)
│
└─ Parse response into hw fields:
   ├─ hw->fw_branch  = resp->fw_branch
   ├─ hw->fw_maj_ver = resp->fw_major
   ├─ hw->fw_min_ver = resp->fw_minor
   ├─ hw->fw_patch   = resp->fw_patch
   ├─ hw->fw_build   = le32_to_cpu(resp->fw_build)
   ├─ hw->api_branch = resp->api_branch
   ├─ hw->api_maj_ver = resp->api_major
   ├─ hw->api_min_ver = resp->api_minor
   └─ hw->api_patch   = resp->api_patch
```

### 6.2. `ice_aq_ver_check()` — `ice_controlq.c:498`

Version compatibility logic:

```
ice_aq_ver_check(hw)                                ice_controlq.c:498
│
├─ Determine expected API version by mac_type:
│  ├─ E810:     EXP_FW_API_VER_MAJOR=1, MINOR=5    ice_controlq.h:10-11
│  ├─ E830:     EXP_FW_API_VER_MAJOR=1, MINOR=7    ice_controlq.h:12-13
│  └─ Default:  EXP_FW_API_VER_MAJOR=1, MINOR=5
│
├─ If hw->api_maj_ver > expected_major:
│  └─ REFUSE TO LOAD — return false (FW too new, driver can't handle)
│
├─ If hw->api_maj_ver == expected_major:
│  ├─ If hw->api_min_ver > (expected_minor + 2):
│  │  └─ WARN: "FW API minor version greater than expected"
│  └─ If hw->api_min_ver < (expected_minor - 2):
│     └─ WARN: "FW API minor version less than expected"
│
├─ If hw->api_maj_ver < expected_major:
│  └─ WARN: "Old FW API" — but continues loading
│
└─ Return true (allow loading in all cases except api_maj > expected)
```

**Key takeaway for userspace**: The only hard failure is when the FW API major version
is HIGHER than what the driver expects. Everything else produces warnings but proceeds.

---

## 7. NVM Initialization

`ice_init_nvm()` — `ice_nvm.c:1113`

```
ice_init_nvm(hw)                                    ice_nvm.c:1113
│
├─ Read GLNVM_GENS register                          :1129
│  ├─ Extract SR word size: GLNVM_GENS_SR_SIZE field
│  │  └─ flash->sr_words = BIT(sr_size) * 2048 / sizeof(u16)
│  └─ Extract flash_size: GLNVM_GENS_BANK_SIZE field
│     └─ flash->flash_size = (flash_size + 1) * 256 * 1024  (in bytes)
│
├─ Read NVM module pointer and length (AQ read)       :1147
│
├─ Read active NVM bank info                          :1153
│  └─ Reads E810_GL_FWSTS4 or GL_FWSTS4 register
│     to determine active/inactive banks
│
├─ Read NVM version from Shadow RAM                   :1159
│  └─ ice_read_sr_word(hw, ICE_SR_NVM_DEV_STARTER_VER)
│
├─ Read EETRACK ID (NVM tracking ID)                  :1167
│  └─ Two 16-bit reads at ICE_SR_NVM_EETRACK_LO/HI
│
├─ Read OEM version                                   :1178
│
└─ Read NetList module info                           :1192
   └─ Reads netlist bank pointer, version (major.minor.type.rev)
```

---

## 8. Capability Discovery

### 8.1. `ice_get_caps()` — `ice_common.c:3290`

```
ice_get_caps(hw)                                    ice_common.c:3290
│
├─ ice_discover_dev_caps(hw, &hw->dev_caps)           :3295
│  └─ ice_aq_list_caps(hw, buf, 4096, &count,
│     ice_aqc_opc_list_dev_caps)
│     └─ AQ opcode for device-wide capabilities
│
└─ ice_discover_func_caps(hw, &hw->func_caps)         :3299
   └─ ice_aq_list_caps(hw, buf, 4096, &count,
      ice_aqc_opc_list_func_caps)
      └─ AQ opcode for per-function capabilities
```

### 8.2. Capability Parsing

`ice_parse_common_caps()` — `ice_common.c:2406`

All capabilities come as a list of `{cap_id, number, logical_id, phys_id}` tuples.
Key capabilities parsed:

| Capability ID | Field Set | Description |
|---------------|-----------|-------------|
| `ICE_AQC_CAPS_VALID_FUNCTIONS` | `valid_functions` | Bitmask of valid PFs |
| `ICE_AQC_CAPS_SRIOV` | `sr_iov_1_1` | SR-IOV supported |
| `ICE_AQC_CAPS_DCB` | `dcb` | DCB supported |
| `ICE_AQC_CAPS_RSS` | `rss_table_size`, `rss_table_entry_width` | RSS config |
| `ICE_AQC_CAPS_RXQS` | `num_rxq` | Max RX queues |
| `ICE_AQC_CAPS_TXQS` | `num_txq` | Max TX queues |
| `ICE_AQC_CAPS_MSIX` | `num_msix_vectors` | MSIX vector count |
| `ICE_AQC_CAPS_MAX_MTU` | `max_mtu` | Maximum MTU |
| `ICE_AQC_CAPS_RDMA` | `rdma` | RDMA/RoCE supported |
| `ICE_AQC_CAPS_NVM_VER` | `nvm_ver` | NVM version |
| `ICE_AQC_CAPS_FD` | `fd_fltr_guar/best_effort` | Flow Director filters |

Function-specific caps (from `ice_parse_func_caps()`, `ice_common.c:2666`):
- `num_allocd_vfs`, `vf_base_id` — SR-IOV allocation
- `guar_num_vsi` — Guaranteed VSI count
- PTP/1588 clock info

Device-specific caps (from `ice_parse_dev_caps()`, `ice_common.c:2900`):
- `num_flow_director_fltr` — FD filter count
- `sensor_reading_supported` — Temperature sensor
- `nac_topo` — NAC topology info

---

## 9. MAC Address Reading

`ice_aq_manage_mac_read()` — `ice_common.c:273`

```
ice_aq_manage_mac_read(hw, buf, buf_size)            ice_common.c:273
│
├─ Send AQ command:
│  ├─ opcode = ice_aqc_opc_manage_mac_read (0x0107)
│  ├─ flags = LIBIE_AQ_FLAG_BUF
│  └─ Buffer holds array of ice_aqc_manage_mac_read_resp entries
│
├─ Response contains num_addr MAC addresses            :298
│
└─ Iterate through responses:                          :301
   ├─ For each entry with addr_type == ICE_AQC_MAN_MAC_ADDR_TYPE_LAN:
   │  ├─ Copy to hw->port_info->mac.lan_addr          :317
   │  └─ Copy to hw->port_info->mac.perm_addr         :318
   └─ For WoL MACs: also captured but separate handling
```

**Each response entry contains:**
- `addr_type` — LAN, WoL, etc.
- `mac_addr[6]` — The 6-byte MAC address

---

## 10. Switch Configuration

`ice_get_initial_sw_cfg()` — `ice_switch.c:2470`

```
ice_get_initial_sw_cfg(hw)                           ice_switch.c:2470
│
├─ Allocate switch_info struct                        :2472
│
├─ Send AQ: ice_aqc_opc_get_sw_cfg (get switch config)  :2494
│  └─ Returns list of switch elements (VSI, VEB, etc.)
│
├─ For each element in response:                       :2502
│  ├─ Extract type (VSI, VEB, VEPA, etc.)
│  ├─ Extract swid (switch ID)
│  ├─ Extract pf_vf_num (owning PF/VF)
│  └─ For VEB/VEPA elements:
│     ├─ Determine if this PF is uplink
│     └─ Set hw->evb_veb = true/false
│
└─ Repeat if more data indicated by next_offset
```

---

## 11. VSI Setup

A **VSI (Virtual Station Interface)** is a virtual network port within the device.
Each VSI gets its own set of TX/RX queues, MAC filters, and VLAN filters.
The PF always creates at least one VSI for its own traffic.

### 11.1. `ice_vsi_setup()` — `ice_lib.c:2545`

```
ice_vsi_setup(pf, params)                           ice_lib.c:2545
│
├─ Allocate VSI structure                             :2553
│  └─ ice_vsi_alloc(pf) — finds free slot in pf->vsi[]
│
├─ ice_vsi_cfg(vsi, params)                          :2558
│  └─ [See 11.2]
│
└─ Return vsi pointer
```

### 11.2. `ice_vsi_cfg()` — `ice_lib.c:2468`

```
ice_vsi_cfg(vsi, params)                             ice_lib.c:2468
│
├─ ice_vsi_cfg_def(vsi, params)                      :2478
│  └─ [See 11.3]
│
└─ ice_vsi_cfg_tc_lan(pf, vsi)                       :2487
   └─ Configure Traffic Class and LAN queue mappings
      ├─ Set up queue allocation based on TC config
      └─ Map queues to Traffic Classes
```

### 11.3. `ice_vsi_cfg_def()` — `ice_lib.c:2308`

```
ice_vsi_cfg_def(vsi, params)                         ice_lib.c:2308
│
├─ ice_vsi_set_dflt_alloc(vsi)                       :2333
│  └─ Default queue allocation based on num_online_cpus()
│
├─ ice_vsi_alloc_stat_arrays(vsi)                    :2339
│
├─ ice_vsi_get_qs(vsi)                               :2343
│  └─ Allocate TX and RX queue indices from PF pool
│     Uses pf->avail_txqs / pf->avail_rxqs bitmaps
│
├─ ice_vsi_set_tc_cfg(vsi)                           :2350
│  └─ Set Traffic Class configuration
│
├─ ice_vsi_set_rss_params(vsi)                       :2354
│  └─ Set RSS parameters based on num queues
│
├─ ice_vsi_init(vsi, params)                         :2364
│  └─ [See 11.4 — creates VSI in HW via AQ]
│
├─ ice_vsi_alloc_q_vectors(vsi)                      :2379
│  └─ Allocate interrupt q_vector structures
│
├─ ice_vsi_alloc_rings(vsi)                          :2386
│  └─ Allocate TX and RX ring structures
│
├─ ice_vsi_map_rings_to_vectors(vsi)                 :2403
│  └─ Map TX/RX rings to interrupt vectors (q_vectors)
│
└─ ice_vsi_set_rss_cfg(vsi)                          :2447
   └─ Configure RSS hash function and lookup table
```

### 11.4. `ice_vsi_init()` — `ice_lib.c:1227`

Creates the VSI in hardware via an AQ command:

```
ice_vsi_init(vsi, params)                            ice_lib.c:1227
│
├─ Build VSI context (ice_vsi_ctx):                   :1255
│  ├─ Set vsi_flags based on type:
│  │  ├─ ICE_VSI_PF:   ICE_AQ_VSI_TYPE_PF
│  │  ├─ ICE_VSI_VF:   ICE_AQ_VSI_TYPE_VF
│  │  └─ ICE_VSI_VMDQ2: ICE_AQ_VSI_TYPE_VMDQ2
│  │
│  ├─ Set info.sw_flags:                              :1278
│  │  ├─ DFLT_LAN_ENA — Enable default LAN forwarding
│  │  └─ ALLOW_LB — Allow loopback (for certain types)
│  │
│  ├─ Set info.sw_flags2:                             :1283
│  │  └─ If port_info->is_vf: set VSN for VF traffic
│  │
│  ├─ Set info.inner_vlan_flags                       :1290
│  │
│  ├─ Set info.mapping_flags for queue mapping        :1307
│  │  └─ ICE_AQ_VSI_Q_MAP_CONTIG — Contiguous queue mapping
│  │
│  ├─ Set info.q_mapping[0] = first queue index       :1308
│  ├─ Set info.q_mapping[1] = queue count             :1309
│  │
│  ├─ Set security flags                              :1337
│  │  └─ ICE_AQ_VSI_SEC_FLAG_* for source pruning, etc.
│  │
│  └─ Set info.fd_options for Flow Director           :1358
│
├─ ice_add_vsi(hw, vsi_handle, ctxt)                  :1362
│  └─ AQ command: ice_aqc_opc_add_vsi
│     Creates the VSI in FW, returns HW vsi_num
│
├─ Store results:                                     :1369
│  ├─ vsi->info = ctxt->info  (VSI properties)
│  ├─ vsi->vsi_num = ctxt->vsi_num (HW index)
│  └─ hw->vsi_ctx[handle] = ctxt
│
└─ Return 0 on success
```

---

## 12. Interrupt Scheme

`ice_init_interrupt_scheme()` — `ice_irq.c:129`

```
ice_init_interrupt_scheme(pf)                        ice_irq.c:129
│
├─ total_vectors = hw->func_caps.common_cap.num_msix_vectors  :131
│
├─ Set MSIX ranges:                                   :134-143
│  ├─ pf->msix.min = ICE_MIN_MSIX (default)
│  ├─ pf->msix.max = min(total, default_amount)
│  ├─ pf->msix.total = total_vectors
│  └─ pf->msix.rest = total - max
│
├─ Determine vectors to request:                       :145-148
│  ├─ If pci_msix_can_alloc_dyn(): vectors = msix.min
│  └─ Else: vectors = msix.max
│
├─ pci_alloc_irq_vectors(pdev, min, vectors, PCI_IRQ_MSIX)  :150
│
├─ ice_init_irq_tracker(pf, max, allocated)            :155
│
└─ ice_init_virt_irq_tracker(pf, max, rest)            :157
```

**For userspace driver**: The interrupt scheme translates to VFIO MSI-X vector
management. Key values come from `func_caps.common_cap.num_msix_vectors`.

---

## 13. Link Setup

`ice_init_link()` — `ice_main.c:4859`

```
ice_init_link(pf)                                    ice_main.c:4859
│
├─ ice_init_link_events(pi)                           :4862 → ice_main.c:1206
│  ├─ Set event mask for link status notifications
│  │  └─ Mask includes: link up/down, speed change, AN complete
│  ├─ ice_aq_set_event_mask(pi, mask)
│  │  └─ AQ command to configure which events FW reports
│  └─ ice_aq_get_link_info(pi, enable_lse=true)
│     └─ AQ opcode 0x0607 — get current link status
│        Returns: link_speed, link_up, phy_type, an_complete
│
├─ ice_init_nvm_phy_type(pi)                          :4866
│  └─ Reads NVM for supported PHY types
│     Stores in pf->nvm_phy_type_lo/hi
│
├─ ice_update_link_info(pi)                           :4868
│  └─ Updates link info including media type
│
├─ ice_init_link_dflt_override(pi)                    :4870
│  └─ Reads default link override TLV from NVM
│
├─ If media available:                                :4873
│  ├─ ice_init_phy_user_cfg(pi)                       :4879
│  │  └─ Set PHY config from NVM defaults + user overrides
│  └─ ice_configure_phy(vsi)                          :4884
│     └─ AQ command: ice_aq_set_phy_cfg()
│        Programs PHY with desired link speed, AN mode, FEC, etc.
│
└─ If no media:
   └─ Set ICE_FLAG_NO_MEDIA flag
```

---

## 14. Network Device Registration

The final steps in `ice_load()` that make the device operational:

```
ice_cfg_netdev(vsi)                                  [within ice_load]
├─ alloc_etherdev_mqs(sizeof(ice_netdev_priv), txqs, rxqs)
├─ Set netdev->features (CHECKSUM, TSO, GSO, VLAN, etc.)
├─ Set netdev->min_mtu, max_mtu
├─ Copy MAC address to netdev->dev_addr
└─ Set netdev_ops = &ice_netdev_ops

ice_register_netdev(vsi)
└─ register_netdev(netdev)
   └─ Makes device visible to userspace (ifconfig, ip link, etc.)

ice_napi_add(vsi)
└─ For each q_vector:
   └─ netif_napi_add(netdev, &q_vector->napi, ice_napi_poll)
```

---

## 15. Complete Init Call Graph

Linearized sequence of operations from PCI probe to operational device:

```
1.  pcim_enable_device()               — Enable PCI device
2.  pcim_iomap_regions(BAR0)           — Map BAR0 MMIO
3.  pci_set_master()                   — Enable bus mastering
4.  dma_set_mask_and_coherent(64-bit)  — Configure DMA
5.  ice_set_ctrlq_len()                — Set AQ=192, MBX=64, SBQ=64 entries
6.  ice_set_mac_type()                 — Identify HW variant
7.  Read PF_FUNC_RID                   — Get PF ID
8.  ice_pf_reset()                     — PF reset (write PFGEN_CTRL, poll)
9.  ice_get_itr_intrl_gran()           — Read GL_PWR_MODE_CTL for ITR config
10. ice_create_all_ctrlq()             — Init AQ/SBQ/MBX DMA rings + registers
11. ice_aq_get_fw_ver()                — AQ 0x0001: get FW version
12. ice_aq_ver_check()                 — Validate FW API compatibility
13. __fwlog_init()                     — FW logging init
14. ice_clear_pf_cfg()                 — AQ: clear PF config
15. wr32(PFQF_FD_ENA)                  — Enable Flow Director
16. ice_clear_pxe_mode()               — AQ: clear PXE mode
17. ice_init_nvm()                     — Read NVM info, flash size, versions
18. ice_get_caps()                     — AQ: query device + function capabilities
19. ice_get_initial_sw_cfg()           — AQ: get switch configuration
20. ice_sched_query_res_alloc()        — AQ: query scheduler resources
21. ice_sched_init_port()              — AQ: init scheduler tree
22. ice_aq_get_phy_caps()              — AQ 0x0600: get PHY capabilities
23. ice_aq_get_link_info()             — AQ 0x0607: get link status
24. ice_init_fltr_mgmt_struct()        — Init filter management
25. ice_aq_manage_mac_read()           — AQ 0x0107: read MAC address
26. ice_aq_set_mac_cfg()               — AQ: set max frame size
27. ice_alloc_fd_res_cntr()            — AQ: allocate FD counter
28. ice_init_hw_tbls()                 — Init HW block tables
29. ice_set_pf_caps()                  — Copy caps to PF struct
30. ice_init_interrupt_scheme()        — Allocate MSIX vectors
31. ice_init_pf()                      — Init service timer, mutexes
32. ice_init_pf_sw()                   — Alloc queue bitmaps, create PF VSI
33. ice_vsi_setup() → ice_vsi_init()   — AQ: add_vsi, alloc rings/vectors
34. ice_init_link()                    — Configure PHY, enable link events
35. ice_send_version()                 — AQ: report driver version to FW
36. ice_cfg_netdev()                   — Create and configure net_device
37. ice_init_mac_fltr()                — Add default MAC filter
38. ice_register_netdev()              — Register with network stack
39. ice_napi_add()                     — Register NAPI poll handlers
40. ice_init_rdma()                    — Init RDMA auxiliary device
41. ice_init_features()                — PTP, GNSS, DPLL init
42. ice_init_devlink()                 — Devlink registration
```

---

## 16. Register Reference

Registers directly written/read during initialization:

| Register | Read/Write | Where | Purpose |
|----------|------------|-------|---------|
| `PF_FUNC_RID` | R | ice_common.c:1034 | Get PF function ID |
| `GL_MNG_FWSM` | R | ice_lib.c:1719 | Check recovery mode |
| `GL_PWR_MODE_CTL` | R | ice_common.c:1040 | ITR/INTRL granularity |
| `PFGEN_CTRL` | W+R | ice_common.c:1320,1327 | Trigger + poll PF reset |
| `GLGEN_RSTAT` | R | ice_common.c:1305,1249 | Device active state |
| `GLNVM_ULD` | R | ice_common.c:1266 | Reset done bits |
| `GLGEN_RSTCTL` | R | ice_common.c:1241 | Reset delay value |
| `GLGEN_RTRIG` | W | ice_common.c:1364 | Trigger core/global reset |
| `PF_FW_ATQH` | W | ice_controlq.c:262 | AQ Send Queue head |
| `PF_FW_ATQT` | W+R | ice_controlq.c:262 | AQ Send Queue tail |
| `PF_FW_ATQLEN` | W | ice_controlq.c:262 | AQ Send Queue length + enable |
| `PF_FW_ATQBAL` | W+R | ice_controlq.c:262 | AQ Send Queue base addr low |
| `PF_FW_ATQBAH` | W | ice_controlq.c:262 | AQ Send Queue base addr high |
| `PF_FW_ARQH` | W+R | ice_controlq.c:262 | AQ Recv Queue head |
| `PF_FW_ARQT` | W | ice_controlq.c:262 | AQ Recv Queue tail |
| `PF_FW_ARQLEN` | W | ice_controlq.c:262 | AQ Recv Queue length + enable |
| `PF_FW_ARQBAL` | W+R | ice_controlq.c:262 | AQ Recv Queue base addr low |
| `PF_FW_ARQBAH` | W | ice_controlq.c:262 | AQ Recv Queue base addr high |
| `PF_MBX_ATQLEN` | W | ice_common.c:1316 | Disable MBX before PFR |
| `PF_MBX_ARQLEN` | W | ice_common.c:1316 | Disable MBX before PFR |
| `PFQF_FD_ENA` | W | ice_common.c:1056 | Enable Flow Director |
| `GLNVM_GENS` | R | ice_nvm.c:1129 | NVM/flash size info |
| `GLPCI_CNF2` | R | ice_main.c:5143 | Cacheline size check |
| `GLINT_DYN_CTL(v)` | W | ice.h:730 | Dynamic interrupt enable |
| `GLGEN_SWITCH_MODE_CONFIG` | R | ice_common.c:1174 | C827 PHY detection |

---

## 17. AQ Opcode Reference

AQ commands issued during initialization (in order):

| # | Opcode | Name | File:Line | Purpose |
|---|--------|------|-----------|---------|
| 1 | 0x0001 | `get_ver` | ice_common.c:1988 | Get FW/API version |
| 2 | — | `clear_pf_cfg` | ice_common.c:1051 | Clear PF configuration |
| 3 | — | `clear_pxe_mode` | ice_common.c:1059 | Release PXE boot control |
| 4 | — | `list_dev_caps` | ice_common.c:3295 | Query device capabilities |
| 5 | — | `list_func_caps` | ice_common.c:3299 | Query function capabilities |
| 6 | — | `get_sw_cfg` | ice_switch.c:2494 | Get switch configuration |
| 7 | — | `query_sched_res` | ice_common.c:1093 | Query scheduler resources |
| 8 | — | `query_sched_tree` | ice_common.c:1101 | Query default sched tree |
| 9 | 0x0600 | `get_phy_caps` | ice_common.c:1112 | Get PHY capabilities |
| 10 | 0x0607 | `get_link_info` | ice_common.c:1120 | Get link status |
| 11 | 0x0107 | `manage_mac_read` | ice_common.c:1149 | Read MAC address |
| 12 | — | `set_mac_cfg` | ice_common.c:1154 | Set max frame size |
| 13 | — | `alloc_res` | ice_common.c:1158 | Allocate FD counter |
| 14 | — | `add_vsi` | ice_lib.c:1362 | Create VSI in HW |
| 15 | — | `set_event_mask` | ice_main.c:1206 | Configure link events |
| 16 | — | `set_phy_cfg` | ice_main.c:4884 | Configure PHY/link |
| 17 | — | `driver_ver` | ice_main.c:5138 | Report driver version |

---

## 18. Timing Requirements Summary

Critical delays a userspace driver MUST implement:

| Context | Delay | Type | Location |
|---------|-------|------|----------|
| PF reset poll | 1-2ms per iteration | usleep_range(1000,2000) | ice_common.c:1332 |
| Global reset device active | 100ms per iteration | msleep(100) | ice_common.c:1256 |
| Global reset NVM ready | 10ms per iteration, max 300 | msleep(10) | ice_common.c:1273 |
| AQ init retry | 100ms between retries, max 10 | msleep(100) | ice_controlq.c:763 |
| AQ command initial wait | 5μs | udelay(5) | ice_controlq.c:974 |
| AQ command poll interval | 20μs | rd32_poll_timeout | ice_controlq.c:976 |
| AQ command timeout | ICE_CTL_Q_SQ_CMD_TIMEOUT | rd32_poll_timeout | ice_controlq.c:978 |
| C827 PHY FW load | Up to 30 seconds | Polling loop | ice_common.c:1174 |

---

## Notes for Userspace Driver Implementation

1. **Minimum viable init**: Steps 1-12 of the call graph (through AQ version check)
   give you a working AQ. From there you can issue commands to configure the device.

2. **DMA memory**: All AQ rings and buffers require DMA-coherent memory. In userspace,
   this maps to hugepage-backed memory with known physical addresses (e.g., via VFIO).

3. **BAR0 is the only BAR needed**: All register access goes through BAR0 MMIO.

4. **Reset is mandatory**: The device MUST be reset before use. The PFR sequence
   (write PFGEN_CTRL, poll for completion) is the minimum required reset.

5. **AQ is the gateway**: After AQ init, virtually all device configuration goes
   through AQ commands. The register-level programming is primarily for:
   - Reset control
   - AQ ring setup
   - Interrupt configuration
   - Direct queue head/tail management (data path)

6. **Capability-driven configuration**: The device's capabilities (queue counts,
   vector counts, feature support) come from FW and vary by SKU. The driver must
   query and respect these.

7. **VSI is required for traffic**: At least one VSI must be created (via AQ add_vsi)
   before any traffic can flow. The VSI owns the TX/RX queues.

8. **MAC filter required**: A MAC filter must be added to the switch for the VSI
   to receive unicast traffic addressed to it.
