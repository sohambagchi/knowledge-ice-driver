# DPDK ICE PMD — Hardware Protocol Map

> Comprehensive index into the DPDK Poll Mode Driver for the Intel E810 NIC.
> All paths are relative to `code_refs/dpdk-ice/` unless otherwise noted.
> The PMD-level files live at the top level; shared base/common code lives in
> `base/` and is identical to the Linux `ice` driver's shared layer.

---

## Table of Contents

1. [Init, Probe & Lifecycle](#1-init-probe--lifecycle)
2. [Data Path Rx](#2-data-path-rx)
3. [Data Path Tx](#3-data-path-tx)
4. [Vectorized Paths (AVX2/AVX512)](#4-vectorized-paths-avx2avx512)
5. [Flow & Filter Framework](#5-flow--filter-framework)
6. [DCF (Device Control Forwarding)](#6-dcf-device-control-forwarding)
7. [Traffic Management](#7-traffic-management)
8. [Diagnostics](#8-diagnostics)
9. [Base Directory Survey](#9-base-directory-survey)
10. [Build Configuration](#10-build-configuration)

---

## 1. Init, Probe & Lifecycle

### 1.1 Key Data Structures

**`struct ice_adapter`** — ice_ethdev.h:664

The master per-device structure. Key fields:

| Field | Type | Line | Purpose |
|---|---|---|---|
| `hw` | `struct ice_hw` | — | Embedded hardware abstraction (shared base code) |
| `pf` | `struct ice_pf` | — | PF-level state (VSI, FDIR, TM, devargs) |
| `devargs` | `struct ice_devargs` | — | Parsed device arguments |
| `active_pkg_type` | `enum ice_pkg_type` | — | Loaded DDP package type |
| `is_safe_mode` | `bool` | — | Safe mode (no DDP) flag |
| `ptp_ena` | `bool` | — | PTP enabled flag |
| `rx_func_type` | `enum ice_rx_func_type` | — | Selected Rx burst function type |
| `tx_func_type` | `enum ice_tx_func_type` | — | Selected Tx burst function type |
| `rx_use_avx2` / `rx_use_avx512` | `bool` | — | CPU SIMD capability flags |
| `ptype_tbl[]` | `uint32_t` | — | HW ptype → RTE ptype lookup table |
| `flow_engines_disabled` | `bool` | — | Flow engine disable flag |

**`struct ice_pf`** — ice_ethdev.h:564

| Field | Type | Line | Purpose |
|---|---|---|---|
| `adapter` | `struct ice_adapter *` | — | Back-pointer to parent adapter |
| `main_vsi` | `struct ice_vsi *` | — | Primary PF VSI |
| `fdir` | `struct ice_fdir_info` | — | FDIR state (VSI, queues, filters, profiles) |
| `hw_prof_cnt[]` | — | — | Per-block HW profile reference counts |
| `tm_conf` | `struct ice_tm_conf` | — | Traffic management config |
| `supported_rxdid` | `uint64_t` | — | Bitmap of supported Rx descriptor IDs |
| `proto_xtr` | — | — | Per-queue protocol extraction config |

**`struct ice_vsi`** — ice_ethdev.h:306

| Field | Type | Line | Purpose |
|---|---|---|---|
| `adapter` | `struct ice_adapter *` | — | Back-pointer |
| `vsi_id` | `uint16_t` | — | VSI ID from firmware |
| `nb_qps` | `uint16_t` | — | Number of queue pairs |
| `base_queue` | `uint16_t` | — | First queue index in PF space |
| `info` | `struct ice_vsi_ctx_info` | — | VSI properties from firmware |
| `msix_intr` | `uint16_t` | — | MSI-X interrupt base |
| `broadcast_filter_exist` | `bool` | — | Broadcast filter installed flag |

**`struct ice_fdir_info`** — ice_ethdev.h:455
- Fields: `fdir_vsi`, `fdir_nb_qps`, `rxq`/`txq`, `match_counter`/`hash_table`/`fdir_filter_list`
  (filter tracking), `fdir_fltr_cnt[]`, `fdir_guarantee_total_space`/`fdir_best_effort_total_space`,
  `prg_pkt`/`dma_addr` (programming packet DMA buffer), `fdir_prof` (per-ptype HW profiles)

**`struct ice_fdir_filter_conf`** — ice_ethdev.h:381
- Fields: `input` (ice_fdir_fltr), `input_set_i`/`input_set_o` (bit masks of matched fields),
  `counter` (shared counter), `mark_flag`/`mark_id` (FDIR mark), `banked`

**`struct ice_tm_node`** — ice_ethdev.h:517
- Fields: `node_type` (PORT/TC_NODE/QUEUE_GROUP/QUEUE), `tm_id`, `priority`, `weight`,
  `shaper_profile`, `parent`, `reference_count`, `sched_node` (ice_sched_node pointer)

**`struct ice_tm_conf`** — ice_ethdev.h:532
- Fields: `shaper_profile_list`, `node_list` (per-level TAILQ lists), `committed` flag,
  `nb_tc_node`/`nb_qg_node`/`nb_q_node` (topology counts), `clear_on_fail`

**`struct ice_devargs`** — ice_ethdev.h:620
- Fields: `proto_xtr_dflt`, `proto_xtr[]`, `safe_mode_support`, `ddp_filename[]`,
  `default_mac_disable`, `mbuf_check`, `rx_low_latency`, `tm_exposed_levels` (3 or 4),
  `source_prune_ena`, `link_state_on_close` (0=DOWN, 1=KEEP)

### 1.2 Key Enums

**`enum ice_pkg_type`** — ice_ethdev.h:183
- Values: `ICE_PKG_TYPE_UNKNOWN`, `ICE_PKG_TYPE_OS_DEFAULT`, `ICE_PKG_TYPE_COMMS`

**`enum ice_rx_func_type`** — ice_ethdev.h:195
- Values: `ICE_RX_DEFAULT`, `ICE_RX_BULK_ALLOC`, `ICE_RX_SCATTERED`, `ICE_RX_SSE`,
  `ICE_RX_AVX2`, `ICE_RX_AVX2_OFFLOAD`, `ICE_RX_SSE_SCATTERED`, `ICE_RX_AVX2_SCATTERED`,
  `ICE_RX_AVX2_SCATTERED_OFFLOAD`, `ICE_RX_AVX512`, `ICE_RX_AVX512_OFFLOAD`,
  `ICE_RX_AVX512_SCATTERED`, `ICE_RX_AVX512_SCATTERED_OFFLOAD`

**`enum ice_tx_func_type`** — ice_ethdev.h:209
- Values: `ICE_TX_DEFAULT`, `ICE_TX_SIMPLE`, `ICE_TX_SSE`, `ICE_TX_AVX2`,
  `ICE_TX_AVX2_OFFLOAD`, `ICE_TX_AVX512`, `ICE_TX_AVX512_OFFLOAD`

**`enum proto_xtr_type`** — ice_ethdev.h:356
- Values: `PROTO_XTR_NONE`, `PROTO_XTR_VLAN`, `PROTO_XTR_IPV4`, `PROTO_XTR_IPV6`,
  `PROTO_XTR_IPV6_FLOW`, `PROTO_XTR_TCP`, `PROTO_XTR_IP_OFFSET`

**`enum ice_fdir_tunnel_type`** — ice_ethdev.h:367
- Values: `ICE_FDIR_TUNNEL_TYPE_NONE`, `ICE_FDIR_TUNNEL_TYPE_VXLAN`,
  `ICE_FDIR_TUNNEL_TYPE_GTPU`, `ICE_FDIR_TUNNEL_TYPE_GTPU_EH`,
  `ICE_FDIR_TUNNEL_TYPE_L2TPV2`, `ICE_FDIR_TUNNEL_TYPE_ECPRI`

### 1.3 Key #defines

```
ICE_MAX_QP_NUM_PER_VF      16      ice_ethdev.h:21
ICE_DEFAULT_QP_NUM_FDIR    1       ice_ethdev.h:22
ICE_VFTA_SIZE              128     ice_ethdev.h:24
ICE_MAX_NUM_QUEUES_LV      1024    ice_ethdev.h:25
ICE_CFG_PKT_LEN            64      ice_ethdev.h:26
ICE_BUF_SIZE_MIN           1024    ice_ethdev.h:27
ICE_FRAME_SIZE_MAX         9728    ice_ethdev.h:28
ICE_QUEUE_BASE_ADDR_UNIT   128     ice_ethdev.h:29
ICE_DEFAULT_RX_FREE_THRESH 32      ice_ethdev.h:36
ICE_DEFAULT_RX_PTHRESH     8       ice_ethdev.h:37
ICE_DEFAULT_TX_FREE_THRESH 32      ice_ethdev.h:40
ICE_DEFAULT_TX_PTHRESH     32      ice_ethdev.h:41
ICE_DEFAULT_TX_RSBIT_THRESH 32     ice_ethdev.h:43
```

DDP package search paths:
```
ICE_PKG_FILE_DEFAULT               "/lib/firmware/intel/ice/ddp/ice.pkg"         ice_ethdev.h:51
ICE_PKG_FILE_UPDATES               "/lib/firmware/updates/intel/ice/ddp/ice.pkg" ice_ethdev.h:52
ICE_PKG_FILE_SEARCH_PATH_DEFAULT   "/lib/firmware/intel/ice/ddp/"                ice_ethdev.h:55
ICE_PKG_FILE_SEARCH_PATH_UPDATES   "/lib/firmware/updates/intel/ice/ddp/"        ice_ethdev.h:56
```

Feature flags:
```
ICE_FLAG_RSS                       BIT_ULL(0)    ice_ethdev.h:101
ICE_FLAG_DCB                       BIT_ULL(1)    ice_ethdev.h:102
ICE_FLAG_VF_MAC_BY_PF              BIT_ULL(6)    ice_ethdev.h:103
ICE_FLAG_FIRMWARE_LOG_SUPPORT      BIT_ULL(7)    ice_ethdev.h:104
ICE_FLAG_PTP_SUPPORT               BIT_ULL(8)    ice_ethdev.h:105
ICE_FLAG_DEFAULT_MAC_ADDRESS       BIT_ULL(11)   ice_ethdev.h:108
```

Accessor macros:
```
ICE_DEV_PRIVATE_TO_PF(adapter)         ice_ethdev.h:714
ICE_DEV_PRIVATE_TO_HW(adapter)         ice_ethdev.h:716
ICE_DEV_PRIVATE_TO_ADAPTER(adapter)    ice_ethdev.h:718
ICE_VSI_TO_HW(vsi)                     ice_ethdev.h:722
ICE_VSI_TO_PF(vsi)                     ice_ethdev.h:724
```

### 1.4 PCI Registration

```
rte_ice_pmd (struct rte_pci_driver)           ice_ethdev.c:7685
RTE_PMD_REGISTER_PCI(net_ice, rte_ice_pmd)    ice_ethdev.c:7693
ice_pci_probe()                                ice_ethdev.c:7667
ice_pci_remove()                               ice_ethdev.c:7675
pci_id_ice_map[]                               ice_ethdev.c:250    (E810-C, E810-XXV, E822/E823, E830)
```

### 1.5 dev_ops Table

**`ice_eth_dev_ops`** — ice_ethdev.c:275

```c
static const struct eth_dev_ops ice_eth_dev_ops = {
    .dev_configure              = ice_dev_configure,
    .dev_start                  = ice_dev_start,
    .dev_stop                   = ice_dev_stop,
    .dev_close                  = ice_dev_close,
    .dev_reset                  = ice_dev_reset,
    .dev_set_link_up            = ice_dev_set_link_up,
    .dev_set_link_down          = ice_dev_set_link_down,
    .rx_queue_start             = ice_rx_queue_start,
    .rx_queue_stop              = ice_rx_queue_stop,
    .tx_queue_start             = ice_tx_queue_start,
    .tx_queue_stop              = ice_tx_queue_stop,
    .rx_queue_setup             = ice_rx_queue_setup,
    .rx_queue_release           = ice_rx_queue_release,
    .tx_queue_setup             = ice_tx_queue_setup,
    .tx_queue_release           = ice_tx_queue_release,
    .dev_infos_get              = ice_dev_info_get,
    .dev_supported_ptypes_get   = ice_dev_supported_ptypes_get,
    .link_update                = ice_link_update,
    .promiscuous_enable         = ice_promisc_enable,
    .promiscuous_disable        = ice_promisc_disable,
    .allmulticast_enable         = ice_allmulti_enable,
    .allmulticast_disable        = ice_allmulti_disable,
    .mac_addr_set               = ice_macaddr_set,
    .mac_addr_add               = ice_macaddr_add,
    .mac_addr_remove            = ice_macaddr_remove,
    .vlan_filter_set            = ice_vlan_filter_set,
    .vlan_offload_set           = ice_vlan_offload_set,
    .vlan_tpid_set              = ice_vlan_tpid_set,
    .vlan_pvid_set              = ice_vlan_pvid_set,
    .reta_update                = ice_rss_reta_update,
    .reta_query                 = ice_rss_reta_query,
    .rss_hash_update            = ice_rss_hash_update,
    .rss_hash_conf_get          = ice_rss_hash_conf_get,
    .stats_get                  = ice_stats_get,
    .stats_reset                = ice_stats_reset,
    .xstats_get                 = ice_xstats_get,
    .xstats_get_names           = ice_xstats_get_names,
    .fw_version_get             = ice_fw_version_get,
    .flow_ops_get               = ice_dev_flow_ops_get,
    .tm_ops_get                 = ice_tm_ops_get,
    .timesync_enable            = ice_timesync_enable,
    .timesync_disable           = ice_timesync_disable,
    .timesync_read_rx_timestamp = ice_timesync_read_rx_timestamp,
    .timesync_read_tx_timestamp = ice_timesync_read_tx_timestamp,
    .timesync_adjust_time       = ice_timesync_adjust_time,
    .timesync_read_time         = ice_timesync_read_time,
    .fec_get_capability         = ice_fec_get_capability,
    .fec_get                    = ice_fec_get,
    .fec_set                    = ice_fec_set,
    /* ~60 total callbacks */
};
```

### 1.6 Init Sequence

| Function | Line | Purpose |
|---|---|---|
| `ice_dev_init` | 2591 | **Main init**: assigns dev_ops, calls `ice_init_hw`, loads DDP, calls `ice_pf_setup`, inits RSS/FDIR/flow/TM/PTP |
| `ice_dev_uninit` | 3024 | Calls `ice_dev_close` |
| `ice_dev_configure` | 3864 | Validates config, inits RSS, DCB |
| `ice_dev_start` | 4371 | Starts all Tx then Rx queues, selects burst functions, configures VLAN offload, binds interrupts, enables promisc/broadcast, sets link, enables PTP |
| `ice_dev_stop` | 2864 | Stops all Rx then Tx queues, disables interrupts, resets link |
| `ice_dev_close` | 2954 | Calls stop, tears down FDIR/flow/TM, frees all queues, calls `ice_deinit_hw` |
| `ice_dev_reset` | 4495 | Calls `ice_dev_uninit` then `ice_dev_init` |

### 1.7 Internal Init Helpers

| Function | Line | Purpose |
|---|---|---|
| `ice_pf_sw_init` | 1659 | Determines max queue pairs, sets flags (FDIR, RSS, DCB) |
| `ice_pf_setup` | 1906 | Creates main VSI via `ice_setup_vsi`, initializes TM hidden layers |
| `ice_setup_vsi` | 1686 | Creates VSI (PF or CTRL type), TC queue mapping, MAC filter for default address |
| `ice_load_pkg` | 2006 | Searches for DDP package file, loads via `ice_copy_and_init_pkg` |
| `ice_init_controlq_parameter` | 477 | Sets adminq/mailboxq/sbq ring sizes (64/32/32) |
| `ice_parse_devargs` | 2359 | Parses all devargs: proto_xtr, safe_mode, pipeline_mode, ddp_filename, mbuf_check, rx_low_latency |
| `ice_init_rss` | 3703 | Programs RSS key, LUT, and hash configuration |
| `ice_rss_hash_set` | 3505 | Programs RSS hash for all protocol combinations |

### 1.8 Link Management

| Function | Line | Purpose |
|---|---|---|
| `ice_link_update` | 4691 | Queries HW link status via AQ, maps speed to RTE_ETH_SPEED |
| `ice_phy_conf_link` | 4846 | Programs PHY configuration via AQ |
| `ice_dev_set_link_up` | 4843 | Calls `ice_phy_conf_link` |
| `ice_dev_set_link_down` | 4911 | Sets link down via `ice_aq_set_link_restart_an` with link_flags_mask=0 |

### 1.9 Interrupt Handling

| Function | Line | Purpose |
|---|---|---|
| `ice_interrupt_handler` | 1489 | Reads PFINT_OICR, dispatches: link update, GRST, HMC error, PE criteria, PCI exception, MDD, VFLR, firmware event |
| `ice_pf_enable_irq0` | 1394 | Enables PFINT_OICR interrupt causes (link, GRST, HMC, mailbox, PPS) |
| `ice_pf_disable_irq0` | 1429 | Masks all PFINT_OICR causes, writes ITR0 |
| `ice_rxq_intr_setup` | 4244 | Allocates intr_handle vectors, configures Rx queue→MSI-X mapping |
| `ice_vsi_queues_bind_intr` | 4161 | Binds each Rx queue to MSI-X vector via QINT_RQCTL/TQCTL |

### 1.10 MAC, VLAN & Promiscuous

| Function | Line | Purpose |
|---|---|---|
| `ice_add_mac_filter` | 1100 | Adds MAC filter via `ice_fltr_add_mac` |
| `ice_remove_mac_filter` | 1164 | Removes MAC filter via `ice_fltr_remove_mac` |
| `ice_macaddr_set` | 4954 | Sets primary MAC: removes old, adds new |
| `ice_macaddr_add` | 5001 | Adds secondary MAC address |
| `ice_macaddr_remove` | 5021 | Removes secondary MAC address |
| `ice_vlan_filter_set` | 5038 | Adds/removes VLAN filter |
| `ice_vlan_offload_set` | 5420 | Configures strip/filter/qinq/extend offloads |
| `ice_vlan_pvid_set` | 6057 | Sets port VLAN ID |
| `ice_vlan_tpid_set` | 6135 | Configures VLAN TPID (inner/outer) |
| `ice_promisc_enable` | 5706 | Enables unicast/multicast promiscuous |
| `ice_promisc_disable` | 5735 | Disables promiscuous |
| `ice_allmulti_enable` | 5764 | Enables all-multicast |
| `ice_allmulti_disable` | 5789 | Disables all-multicast |

### 1.11 Statistics

| Function | Line | Purpose |
|---|---|---|
| `ice_read_stats_registers` | 6526 | Reads all HW stat registers (GLPRT_*), handles 40-bit counter wraparound |
| `ice_update_vsi_stats` | 6441 | Reads per-VSI Rx/Tx byte/packet/error counters |
| `ice_stats_get` | 6749 | Combines VSI + port stats into `rte_eth_stats` |
| `ice_stats_reset` | 6836 | Snapshots current stats as baseline |
| `ice_xstats_get` | 6878 | Returns all extended stats (VSI + port) |
| `ice_xstats_get_names` | 6927 | Returns xstat name strings |

xstats name tables:
```
ice_stats_strings[]         ice_ethdev.c:357   (VSI-level: rx/tx bytes, unicast, multicast, broadcast, errors)
ice_hw_port_strings[]       ice_ethdev.c:378   (port-level: CRC, oversize, jabber, size buckets, MAC faults)
```

### 1.12 PTP / Timesync

| Function | Line | Purpose |
|---|---|---|
| `ice_timesync_enable` | 7055 | Enables PTP: configures PHC, enables Tx/Rx timestamps |
| `ice_timesync_disable` | 7294 | Disables PTP timestamping |
| `ice_timesync_read_rx_timestamp` | 7102 | Reads Rx timestamp from PHY |
| `ice_timesync_read_tx_timestamp` | 7122 | Reads Tx timestamp from PHY |
| `ice_timesync_adjust_time` | 7162 | Adjusts PTP clock by delta |
| `ice_timesync_adjust_freq` | 7205 | Adjusts PTP clock frequency (PPB) |
| `ice_timesync_write_time` | 7254 | Sets PTP clock time |
| `ice_timesync_read_time` | 7271 | Reads PTP clock time |

### 1.13 FEC

| Function | Line | Purpose |
|---|---|---|
| `ice_fec_get_capability` | 7482 | Queries FEC capabilities from PHY |
| `ice_fec_get` | 7507 | Gets current FEC mode |
| `ice_fec_set` | 7581 | Sets FEC mode (Auto/Off/RS/BaseR) |

### 1.14 Misc

| Function | Line | Purpose |
|---|---|---|
| `ice_dev_info_get` | 4518 | Populates `rte_eth_dev_info`: max queues, offloads, speed caps (up to 200G) |
| `ice_fw_version_get` | 4659 | Returns FW/API/ROM version string |
| `ice_dev_udp_tunnel_port_add` | 6982 | Adds UDP tunnel port (VXLAN/GENEVE) |
| `ice_dev_udp_tunnel_port_del` | 7011 | Removes UDP tunnel port |
| `ice_get_eeprom` | 6171 | Reads NVM via AQ |
| `ice_get_module_info` | 6200 | Gets SFP/QSFP module info |
| `ice_get_module_eeprom` | 6265 | Reads module EEPROM |
| `ice_res_pool_init` | 838 | Initializes free resource pool |
| `ice_res_pool_alloc` | 869 | First-fit allocation from pool |
| `ice_get_dcb_info` | 3991 | Returns DCB info (num TCs, prio→TC mapping, bw per TC) |

### 1.15 Devargs

```
ICE_PROTO_XTR_ARG               "proto_xtr"              ice_ethdev.c:32
ICE_SAFE_MODE_SUPPORT_ARG       "safe-mode-support"      ice_ethdev.c:33
ICE_PIPELINE_MODE_SUPPORT_ARG   "pipeline-mode-support"  ice_ethdev.c:34
ICE_DEFAULT_MAC_DISABLE         "default-mac-disable"    ice_ethdev.c:35
ICE_MBUF_CHECK_ARG              "mbuf_check"             ice_ethdev.c:36
ICE_RX_LOW_LATENCY_ARG          "rx_low_latency"         ice_ethdev.c:37
ICE_DDP_FILENAME                "ddp_filename"           ice_ethdev.c:38
ICE_TM_EXPOSED_LEVELS_ARG       "tm_exposed_levels"      ice_ethdev.c:39
ICE_SOURCE_PRUNE_ARG            "source_prune"           ice_ethdev.c:40
ICE_LINK_STATE_ON_CLOSE_ARG     "link_state_on_close"    ice_ethdev.c:41
```

---

## 2. Data Path Rx

### 2.1 Key Constants

```
ICE_MIN_RING_DESC       64        ice_rxtx.h:24
ICE_MAX_RING_DESC       8160      ice_rxtx.h:25
ICE_DMA_MEM_ALIGN       4096      ice_rxtx.h:31
ICE_DESCS_PER_LOOP_AVX  8         ice_rxtx.h:33
```

Offload masks:
```
ICE_RX_SCALAR_OFFLOADS     ice_rxtx.h:82   (VLAN_STRIP, CHECKSUM, SCATTER, TIMESTAMP, BUFFER_SPLIT)
ICE_RX_VECTOR_OFFLOADS     ice_rxtx.h:97   (VLAN_STRIP, CHECKSUM, RSS_HASH, TIMESTAMP)
```

### 2.2 Rx Descriptor Structures

**`union ice_16byte_rx_desc`** — base/ice_lan_tx_rx.h:10
- Two views: `read` (pkt_addr + hdr_addr) and `wb` (status_error0 + length + ptype + flexbytes)

**`union ice_32byte_rx_desc`** — base/ice_lan_tx_rx.h:33
- Same as 16-byte with extra 16 bytes of flex words

**`union ice_32b_rx_flex_desc`** — base/ice_lan_tx_rx.h:443
- Profile-specific sub-structs for NIC (RxDID 2), SW (RxDID 3), etc.

**`struct ice_32b_rx_flex_desc_comms`** — base/ice_lan_tx_rx.h:710
- Used for Comms package profiles (RxDID 16-21): flex words for metadata extraction

**`struct ice_32b_rx_flex_desc_comms_ovs`** — ice_rxtx.h:180
- Overlay for RxDID 22 (OVS profile): fields for src_vsi, rsvd, hash

**`struct ice_rlan_ctx`** (RLAN Rx queue context) — base/ice_lan_tx_rx.h:948
- HW context written to program an Rx queue:

```
 Field       Bits   Notes
 ─────────   ────   ────────────────────────────────────────
 head               Current head pointer
 cpuid              CPU ID for interrupt affinity
 base               DMA base address >> 7
 qlen               Queue length (number of descriptors)
 dbuf               Data buffer size >> 7
 hbuf               Header buffer size >> 6
 dtype              Split mode (NO_SPLIT / HEADER_SPLIT / SPLIT_ALWAYS)
 dsize              Descriptor size (0=16B, 1=32B)
 crcstrip           Strip CRC from packets
 l2tsel             L2 tag position selection
 hsplit_0           Header split mode
 showiv             Strip outer VLAN in insertion offload
 rxmax              Maximum frame size
 tphrdesc_ena       TPH for Rx descriptors
 tphdata_ena        TPH for data buffers
 tphhead_ena        TPH for header buffers
```

**`enum ice_rx_dtype`** — ice_rxtx.h:153
- `ICE_RX_DTYPE_NO_SPLIT=0`, `ICE_RX_DTYPE_HEADER_SPLIT=1`, `ICE_RX_DTYPE_SPLIT_ALWAYS=2`

**`enum ice_rxdid`** — base/ice_lan_tx_rx.h:746
- Key values: `LEGACY_0=0`, `LEGACY_1=1`, `FLEX_NIC=2`, `FLEX_NIC_2=6`,
  `COMMS_GENERIC=16`, `COMMS_AUX_VLAN=17`, `COMMS_AUX_IPV4=18`, `COMMS_AUX_IPV6=19`,
  `COMMS_AUX_IPV6_FLOW=20`, `COMMS_AUX_TCP=21`, `COMMS_OVS=22`, `COMMS_AUX_IP_OFFSET=25`

**Rx descriptor status bits** (`enum ice_rx_desc_status_bits`) — base/ice_lan_tx_rx.h:221
- Key: `DD_S=0`, `EOF_S=1`, `L2TAG1P_S=2`, `L3L4P_S=3`, `CRCP_S=4`,
  `TSYNINDX_S=5` (2 bits), `TSYNVALID_S=7`, `FLM_S=11` (FDIR match)

**Rx flex descriptor status bits** — base/ice_lan_tx_rx.h:881-913
- `STATUS0_DD_S=0`, `STATUS0_EOF_S=1`, `STATUS0_L2TAG1P_S=2`,
  `STATUS0_XSUM_IPE_S=3`, `STATUS0_XSUM_L4E_S=4`, `STATUS0_XSUM_EIPE_S=5`

### 2.3 Rx Queue Setup & Lifecycle

| Function | Line | Purpose |
|---|---|---|
| `ice_rx_queue_setup` | 1266 | Allocates `ci_rx_queue`, DMA ring, SW ring; configures offloads (proto_xtr, buffer split) |
| `ice_rx_queue_release` | 1440 | Frees Rx queue resources |
| `ice_rx_queue_start` | 654 | Programs HW queue via `ice_program_hw_rx_queue`, allocates mbufs, enables queue via `QRX_CTRL` |
| `ice_rx_queue_stop` | 714 | Calls `ice_switch_rx_queue(false)`, resets SW ring |
| `ice_program_hw_rx_queue` | 244 | Programs RLAN context (base addr, qlen, dbuf, dsize=32b, crcstrip, rxmax, dtype, RXDID), writes via `ice_write_rxq_ctx`, writes tail register |
| `ice_alloc_rx_queue_mbufs` | 453 | Allocates one mbuf per descriptor, writes pkt_addr to descriptor; handles buffer split |
| `ice_switch_rx_queue` | 543 | Writes `QRX_CTRL` register to enable/disable, polls for completion |
| `ice_reset_rx_queue` | 621 | Zeros all descriptors, resets head/tail pointers |
| `ice_rx_queue_count` | 1796 | Counts available descriptors (DD bit set) |
| `ice_rx_descriptor_status` | 2525 | Returns status of specific descriptor |

### 2.4 FDIR Queue Setup

| Function | Line | Purpose |
|---|---|---|
| `ice_fdir_program_hw_rx_queue` | 924 | Programs FDIR Rx queue with `RXDID_LEGACY_1`, 32-byte descriptors |
| `ice_fdir_rx_queue_start` | 997 | Starts FDIR Rx queue |
| `ice_fdir_tx_queue_start` | 1036 | Starts FDIR Tx queue |
| `ice_fdir_rx_queue_stop` | 1204 | Stops FDIR Rx queue |
| `ice_fdir_tx_queue_stop` | 1225 | Stops FDIR Tx queue |

### 2.5 Rx Descriptor Processing Helpers

| Function | Line | Purpose |
|---|---|---|
| `ice_rxd_to_pkt_fields_by_comms_generic` | 74 | Extracts RSS hash and FDIR info from comms profile flex desc |
| `ice_rxd_to_pkt_fields_by_comms_ovs` | 96 | Extracts hash from OVS profile (RxDID 22) |
| `ice_rxd_to_pkt_fields_by_comms_aux_v1` | 121 | Extracts protocol metadata (VLAN, IPv4/6, TCP) from aux flex desc |
| `ice_rxd_to_pkt_fields_by_comms_aux_v2` | 165 | Extracts IP offset from aux flex desc v2 |
| `rxd_to_pkt_fields_ops[]` | 205 | Dispatch table indexed by `proto_xtr_type` |
| `ice_rxd_error_to_pkt_flags` | 1832 | Converts Rx descriptor error bits → RTE_MBUF_F_RX_IP/L4_CKSUM flags |
| `ice_rxd_to_vlan_tci` | 1869 | Extracts VLAN TCI from descriptor, handles inner/outer VLAN |

### 2.6 Rx Burst Functions

**Main scalar Rx (`ice_recv_pkts`)** — ice_rxtx.c:2727
- Processes one descriptor at a time
- Checks DD bit, extracts pkt_len/data_len, handles CRC strip
- Calls `ice_rxd_to_vlan_tci`, `rxd_to_pkt_fields_ops[proto_xtr]`, `ice_rxd_error_to_pkt_flags`
- Maps HW ptype via `ptype_tbl`
- Reads Rx timestamp if enabled; handles buffer split (header segment)

**Scattered Rx (`ice_recv_scattered_pkts`)** — ice_rxtx.c:2219
- Multi-buffer packet assembly: chains segments until EOF bit
- Full CRC removal across segment boundaries
- Same metadata extraction as scalar path on final segment

**Bulk alloc Rx (`ice_recv_pkts_bulk_alloc`)** — ice_rxtx.c:2192
- Wrapper calling `rx_recv_pkts` (line 2148)
- Calls `ice_rx_fill_from_stage` (staged packets) or `ice_rx_scan_hw_ring` (scan new) +
  `ice_rx_alloc_bufs` (bulk refill)

**Scan-based Rx (`ice_rx_scan_hw_ring`)** — ice_rxtx.c:1912
- Scans `ICE_LOOK_AHEAD=8` descriptors at a time
- Checks DD on first, then processes batch
- Handles timestamps, buffer split, VLAN, ptype, proto_xtr
- Stages completed packets for later retrieval

**Bulk refill (`ice_rx_alloc_bufs`)** — ice_rxtx.c:2079
- Allocates `rxq->rx_free_thresh` mbufs via `rte_mempool_get_bulk`
- Initializes mbuf fields and writes descriptor addresses

### 2.7 Rx Path Selection

**`ice_rx_path_infos[]`** — ice_rxtx.c:3256
- Maps `enum ice_rx_func_type` → `{burst_func, info_string, feature_flags}`
- Entries: DEFAULT (scalar), BULK_ALLOC, SCATTERED, SSE, AVX2, AVX2_OFFLOAD,
  SSE_SCATTERED, AVX2_SCATTERED, AVX2_SCATTERED_OFFLOAD, AVX512, AVX512_OFFLOAD,
  AVX512_SCATTERED, AVX512_SCATTERED_OFFLOAD

**`ice_set_rx_function`** — ice_rxtx.c:3362
- If PTP enabled → forces scalar scattered path
- Otherwise → calls `ci_rx_path_select()` which tests SIMD capability, offload
  requirements, scatter needs, bulk alloc eligibility
- Sets `ad->rx_func_type` and `dev->rx_pkt_burst`

### 2.8 Ptype Table

**`ice_get_default_pkt_type`** — ice_rxtx.c:3767
- Returns a static lookup table of `ICE_MAX_PKT_TYPE` entries
- Maps HW ptype index → combination of RTE_PTYPE_L2/L3/L4/TUNNEL/INNER flags
- Covers: Ethernet, IPv4/IPv6 (with/without options), TCP/UDP/SCTP/ICMP,
  GRE/VXLAN/GENEVE/MPLS tunneling, inner L3/L4

**`ice_set_default_ptype_table`** — ice_rxtx.c:4348
- Copies ptype table into adapter

**`ice_dev_supported_ptypes_get`** — ice_rxtx.c:2437
- Returns array of supported ptypes depending on active DDP package

---

## 3. Data Path Tx

### 3.1 Key Constants

```
ICE_TX_OFFLOAD_MASK       ice_rxtx.h:62   (IP_CKSUM, UDP/TCP/SCTP_CKSUM, OUTER_IP_CKSUM,
                                            TCP_TSO, OUTER_UDP_CKSUM, tunnel TSO variants,
                                            MULTI_SEGS, VLAN_INSERT, QINQ_INSERT)
ICE_TX_SCALAR_OFFLOADS    ice_rxtx.h:110  (OFFLOAD_MASK + SEND_ON_TIMESTAMP)
ICE_TX_VECTOR_OFFLOADS    ice_rxtx.h:129  (VLAN_INSERT, QINQ_INSERT, IP/L4_CKSUM,
                                            OUTER_IP_CKSUM, MULTI_SEGS)
```

### 3.2 Tx Descriptor Structures

**`struct ice_tx_desc`** — base/ice_lan_tx_rx.h:1005

```
 Offset  Field                Type      Size   Notes
 ──────  ───────────────────  ────────  ────   ─────────────────────────────────
 0x00    buf_addr             __le64    8B     DMA address of packet data
 0x08    cmd_type_offset_bsz  __le64    8B     Packed fields (see below)
```

**`cmd_type_offset_bsz` field layout:**
```
 Bits    Field      Width   Notes
 ──────  ─────────  ─────   ────────────────────────────────
 [3:0]   dtype      4       Descriptor type (0=DATA, 1=CTX, 15=DESC_DONE)
 [15:4]  cmd        12      Command bits (EOP, RS, IL2TAG1, IIPT, L4T, etc.)
 [33:16] offset     18      MACLEN[6:0], IPLEN[13:7], L4LEN[17:14]
 [49:34] l2tag1     16      L2 tag 1 (VLAN TCI) for insertion
 [63:50] buf_size   14      Buffer size in bytes
```

**`enum ice_tx_desc_cmd_bits`** — base/ice_lan_tx_rx.h:1026
- Key: `EOP=0x0001`, `RS=0x0002`, `IL2TAG1=0x0008`, `DUMMY=0x0010`,
  `IIPT_IPV4=0x0040`, `IIPT_IPV6=0x0060`,
  `L4T_EOFT_TCP=0x0100`, `L4T_EOFT_UDP=0x0300`, `L4T_EOFT_SCTP=0x0200`

**`struct ice_tx_ctx_desc`** — base/ice_lan_tx_rx.h:1074
- Fields: `tunneling_params` (outer IP type/len, L4 tunnel type, NAT len),
  `l2tag2`, `qw1` (dtype, cmd[7], tsyn, l2tag2[16], MSS[14])
- TSO MSS range: `ICE_TXD_CTX_MIN_MSS=64`, `ICE_TXD_CTX_MAX_MSS=9668`

**`enum ice_tx_ctx_desc_cmd_bits`** — base/ice_lan_tx_rx.h:1109
- `TSO=0x01`, `TSYN=0x02`, `IL2TAG2=0x04`, `SWTCH_UPLINK/NOTAG/LOCAL=0x08-0x18`

**Tunneling descriptor fields** — base/ice_lan_tx_rx.h:1128-1152
```
ICE_TXD_CTX_QW0_EIPT_*        Outer IP type: NONE / IPV6 / IPV4_NO_CSUM / IPV4
ICE_TXD_CTX_QW0_L4TUNT_*      Tunnel type: NONE / UDP / GRE
ICE_TXD_CTX_QW0_NATLEN_S      NAT length shift
ICE_TXD_CTX_QW0_DECTTL_S      Decrement TTL shift
```

**`struct ice_tlan_ctx`** (TLAN Tx queue context) — base/ice_lan_tx_rx.h:1164
- HW context for Tx queue: `base`, `port_num`, `cgd_num`, `pf_num`, `vmvf_num`,
  `vmvf_type`, `src_vsi`, `tsyn_ena`, `alt_vlan`, `cpuid`, `wb_mode`, `qlen`,
  `tso_ena`, `tso_qnum`, `legacy_int`, `drop_ena`, `gsc_ena`, `tail`

**`struct ice_txtime`** — ice_rxtx.h:162
- Fields: `hw_addr` (mapped BAR), `lock`, `tail`, `ena`
- For E830 Tx timestamp / time-based queue scheduling

### 3.3 Tx Queue Setup & Lifecycle

| Function | Line | Purpose |
|---|---|---|
| `ice_tx_queue_setup` | 1487 | Allocates `ci_tx_queue`, DMA ring, SW ring; validates `tx_rs_thresh`/`tx_free_thresh` (≤ nb_desc/2 - 2); optionally allocates txtime queue for E830 |
| `ice_tx_queue_release` | 1738 | Frees Tx queue resources |
| `ice_tx_queue_start` | 786 | Builds TLAN context (base, qlen, pf_num, src_vsi, port_num, tso_ena, tsyn_ena), calls `ice_ena_vsi_txq`, writes QTX_COMM_DBELL |
| `ice_tx_queue_stop` | 1147 | Disables txtime if present, calls `ice_dis_vsi_txq` |
| `ice_reset_tx_queue` | 1102 | Zeros all descriptors, resets pointers |

### 3.4 Tx Burst Functions

**Main scalar Tx (`ice_xmit_pkts`)** — ice_rxtx.c:3116
- Delegates to `ci_xmit_pkts` (shared Intel common Tx)
- Supports full offloads: TSO, tunneling, checksum, VLAN insertion, Tx timestamps
- Optional Tx timestamp support for E830 via `ice_write_ts_desc`/`ice_write_ts_tail`

**Simple Tx (`ice_xmit_pkts_simple`)** — ice_rxtx.c:3249
- Delegates to `ci_xmit_pkts_simple` — no offloads, single-segment packets only
- Higher throughput for simple forwarding

**Mbuf check wrapper (`ice_xmit_pkts_check`)** — ice_rxtx.c:3543
- Validates mbuf fields (data_off, data_len, nb_segs, pkt_len, ol_flags) before
  calling actual Tx burst
- Enabled by `mbuf_check` devarg

**Tx prep (`ice_prep_pkts`)** — ice_rxtx.c:3642
- Validates TSO MSS range (64-9668) and segment count
- Calls `rte_net_intel_cksum_prepare` for checksum offload preparation

### 3.5 Tx Helper Functions

| Function | Line | Purpose |
|---|---|---|
| `ice_parse_tunneling_params` | 2895 | Builds tunnel descriptor fields from mbuf ol_flags (VXLAN/GRE/IP tunnels) |
| `ice_build_ctob` | 2977 | Builds `cmd_type_offset_bsz` for data descriptor |
| `ice_calc_context_desc` | 2991 | Determines if context descriptor needed (TSO, timesync, tunneling, QinQ) |
| `ice_set_tso_ctx` | 3005 | Builds context descriptor for TSO: MSS, tunnel params |
| `get_context_desc` | 3034 | Gets next context descriptor, advances tail |
| `ice_get_ts_tail` | 3072 | Reads txtime queue tail |
| `ice_write_ts_desc` | 3078 | Writes Tx timestamp to txtime queue descriptor |
| `ice_write_ts_tail` | 3109 | Advances txtime queue tail register |
| `ice_tx_done_cleanup` | 3231 | Cleans up completed descriptors |

### 3.6 Tx Path Selection

**`ice_tx_path_infos[]`** — ice_rxtx.c:3481
- Maps `enum ice_tx_func_type` → `{burst_func, info_string, feature_flags}`
- Entries: DEFAULT (scalar), SIMPLE, SSE, AVX2, AVX2_OFFLOAD, AVX512, AVX512_OFFLOAD

**`ice_set_tx_function_flag`** — ice_rxtx.c:3436
- Per-queue check: simple Tx allowed if no offloads and single-segment packets

**`ice_set_tx_function`** — ice_rxtx.c:3704
- Selects optimal Tx path via `ci_tx_path_select()`
- If `mbuf_check` devarg enabled → wraps with `ice_xmit_pkts_check`

### 3.7 FDIR Programming

**`ice_fdir_programming`** — ice_rxtx.c:4428
- Programs FDIR rules by sending a programming packet through the FDIR Tx queue
- Waits for completion on FDIR Rx queue
- Uses `ice_fdir_get_prgm_desc` to build filter descriptor

---

## 4. Vectorized Paths (AVX2/AVX512)

### 4.1 Common Vector Helpers

**File:** `ice_rxtx_vec_common.h`

| Function | Line | Purpose |
|---|---|---|
| `ice_tx_desc_done` | 12 | Checks if Tx descriptor has DD bit set |
| `_ice_rx_queue_release_mbufs_vec` | 19 | Frees staged mbufs in vector Rx queue |
| `ice_rx_vec_queue_default` | 54 | Checks single Rx queue: aligned nb_desc, scatter support |
| `ice_tx_vec_queue_default` | 69 | Checks single Tx queue: tx_rs_thresh constraints |
| `ice_rx_vec_dev_check_default` | 82 | Checks all Rx queues for vector eligibility |
| `ice_tx_vec_dev_check_default` | 99 | Checks all Tx queues for vector eligibility |
| `ice_txd_enable_offload` | 116 | Builds Tx descriptor offload fields: VLAN insert, IP/L4 checksum, outer checksum |

### 4.2 AVX2 Rx Path

**File:** `ice_rxtx_vec_avx2.c`

| Function | Line | Purpose |
|---|---|---|
| `ice_rxq_rearm` | 12 | Calls `ci_rxq_rearm` at AVX2 SIMD level |
| `ice_flex_rxd_to_fdir_flags_vec_avx2` | 18 | Extracts FDIR hit flags from flex descriptors using AVX2 intrinsics |
| `_ice_recv_raw_pkts_vec_avx2` | 37 | **Core AVX2 Rx**: processes 8 descriptors per iteration using 256-bit registers; extracts DD/EOF/status, pkt_len, ptype, VLAN, RSS hash, timestamps; shuffles descriptor fields into mbuf format |
| `ice_recv_pkts_vec_avx2` | (macro) | Non-offload AVX2 Rx entry point |
| `ice_recv_pkts_vec_avx2_offload` | (macro) | Offload-aware AVX2 Rx |
| `ice_recv_scattered_pkts_vec_avx2` | (macro) | Scattered AVX2 Rx |
| `ice_recv_scattered_pkts_vec_avx2_offload` | (macro) | Scattered offload AVX2 Rx |

### 4.3 AVX2 Tx Path

**File:** `ice_rxtx_vec_avx2.c`

| Function | Line | Purpose |
|---|---|---|
| `ice_vtx1` | ~810 | Writes single Tx descriptor using 128-bit store |
| `ice_vtx` | ~825 | Batch writes: 4 descriptors at a time using `_mm256_storeu_si256`, remainder via `ice_vtx1` |
| `ice_xmit_fixed_burst_vec_avx2` | 841 | Fixed burst Tx: handles ring wrap, free threshold cleanup |
| `ice_xmit_pkts_vec_avx2` | 928 | Non-offload AVX2 Tx: calls fixed burst in chunks of `tx_rs_thresh` |
| `ice_xmit_pkts_vec_avx2_offload` | 935 | Offload AVX2 Tx: same with `ice_txd_enable_offload` per descriptor |

### 4.4 AVX512 Rx Path

**File:** `ice_rxtx_vec_avx512.c`

| Function | Line | Purpose |
|---|---|---|
| `ice_rxq_rearm` | 12 | Calls `ci_rxq_rearm` at AVX512 SIMD level |
| `ice_flex_rxd_to_fdir_flags_vec_avx512` | 18 | FDIR flag extraction using AVX512 intrinsics |
| `_ice_recv_raw_pkts_vec_avx512` | 37 | **Core AVX512 Rx**: processes 8 descriptors per iteration using 512-bit registers (`__m512i`); uses `_mm512_loadu_si512`, `_mm512_permutexvar_epi32`, `_mm512_mask_blend_epi32`; more compact than AVX2 |
| `ice_recv_pkts_vec_avx512` | (macro) | Non-offload AVX512 Rx entry point |
| `ice_recv_pkts_vec_avx512_offload` | (macro) | Offload AVX512 Rx |
| `ice_recv_scattered_pkts_vec_avx512` | (macro) | Scattered AVX512 Rx |
| `ice_recv_scattered_pkts_vec_avx512_offload` | (macro) | Scattered offload AVX512 Rx |

### 4.5 AVX512 Tx Path

**File:** `ice_rxtx_vec_avx512.c`

| Function | Line | Purpose |
|---|---|---|
| `ice_vtx1` | 850 | Single Tx descriptor write (128-bit) |
| `ice_vtx` | 864 | Batch writes: 4 at a time using `_mm512_storeu_si512` (one 512-bit store = 4 × 16B descriptors) |
| `ice_xmit_fixed_burst_vec_avx512` | 904 | Fixed burst AVX512 Tx with ring wrap handling |
| `ice_xmit_pkts_vec_avx512` | 971 | Non-offload AVX512 Tx entry point |
| `ice_xmit_pkts_vec_avx512_offload` | 993 | Offload AVX512 Tx entry point |

### 4.6 Setup & Check Functions

**File:** `ice_rxtx_vec_avx2.c`

| Function | Line | Purpose |
|---|---|---|
| `ice_rxq_vec_setup` | 942 | Calls `ci_rxq_vec_setup` |
| `ice_rx_vec_dev_check` | 953 | Calls `ice_rx_vec_dev_check_default` |
| `ice_tx_vec_dev_check` | 959 | Calls `ice_tx_vec_dev_check_default` |

---

## 5. Flow & Filter Framework

### 5.1 Flow Framework Types

**`enum ice_flow_engine_type`** — ice_generic_flow.h:460
- `ICE_FLOW_ENGINE_FDIR`, `ICE_FLOW_ENGINE_SWITCH`, `ICE_FLOW_ENGINE_HASH`, `ICE_FLOW_ENGINE_ACL`

**`enum ice_flow_classification_stage`** — ice_generic_flow.h:474
- `ICE_FLOW_STAGE_NONE`, `ICE_FLOW_STAGE_RSS`, `ICE_FLOW_STAGE_PERMISSION`, `ICE_FLOW_STAGE_DISTRIBUTOR`

**`struct ice_flow_engine`** — ice_generic_flow.h:530
- Vtable: `init`, `uninit`, `create`, `destroy`, `query`, `redirect`, `free`
- Fields: `type` (engine_type), `node` (list linkage)

**`struct rte_flow`** — ice_generic_flow.h:544
- Fields: `node` (list linkage), `engine` (pointer to owning engine), `rule` (opaque engine-specific rule)

**`struct ice_flow_parser`** — ice_generic_flow.h:550
- Fields: `engine` (back pointer), `array` (pattern match items), `array_len`, `stage`,
  `parse_pattern_action` (callback)

**Input set bit masks** — ice_generic_flow.h:43-68
- `ICE_INSET_SMAC`, `ICE_INSET_DMAC`, `ICE_INSET_IPV4_SRC`, `ICE_INSET_IPV4_DST`,
  `ICE_INSET_IPV4_TOS`, `ICE_INSET_IPV4_TTL`, `ICE_INSET_TCP_SRC_PORT`,
  `ICE_INSET_TCP_DST_PORT`, `ICE_INSET_VXLAN_VNI`, `ICE_INSET_GTPU_TEID`, etc.

### 5.2 Flow Framework Implementation

**`ice_flow_ops`** — ice_generic_flow.c:50

```c
static const struct rte_flow_ops ice_flow_ops = {
    .validate = ice_flow_validate,
    .create   = ice_flow_create,
    .destroy  = ice_flow_destroy,
    .flush    = ice_flow_flush,
    .query    = ice_flow_query,
};
```

**Pattern type arrays** — ice_generic_flow.c:59-2127
- Massive set of static arrays defining every supported flow pattern (non-tunnel, VXLAN,
  NVGRE, GTPU, PPPoE, ESP, AH, L2TPv3, PFCP, L2TPv2, QinQ, etc.)
- Each array is `rte_flow_item_type[]` terminated by `END`

**`ice_ptype_map[]`** — ice_generic_flow.c:~2130-2277
- Maps pattern arrays to HW ptype values for filter programming

| Function | Line | Purpose |
|---|---|---|
| `ice_search_pattern_match_item` | 2296 | Strips VOID items from user pattern, matches against engine's array |
| `ice_parse_engine_create` | 2360 | Calls parser's `parse_pattern_action`, then engine's `create` |
| `ice_flow_process_filter` | 2428 | **Core dispatch**: tries hash engine first; then ACL→Switch→FDIR |
| `ice_flow_validate` | 2503 | Calls `ice_flow_process_filter` in validate-only mode |
| `ice_flow_create` | 2516 | Calls `ice_flow_process_filter` then `ice_parse_engine_create` |
| `ice_flow_destroy` | 2556 | Calls engine's `destroy`, frees flow |
| `ice_flow_flush` | 2588 | Iterates all flows, destroys each |
| `ice_flow_query` | 2610 | Calls engine's `query` for counter stats |
| `ice_flow_redirect` | 2653 | Redirects all existing flows (e.g., after VSI change) |

### 5.3 Engine Dispatch Order

All engines self-register via `RTE_INIT()` constructors. Dispatch order in
`ice_flow_process_filter` (ice_generic_flow.c:2428):
1. **Hash engine** — always tried first (RSS configuration)
2. **ACL engine** — stage=PERMISSION
3. **Switch engine** — stage=DISTRIBUTOR
4. **FDIR engine** — stage=DISTRIBUTOR

### 5.4 FDIR Engine

**File:** `ice_fdir_filter.c`

FDIR inset #defines (ice_fdir_filter.c:18-136):
```
ICE_FDIR_INSET_ETH             (DMAC | ETHERTYPE)
ICE_FDIR_INSET_ETH_IPV4        (ETH_TYPE | IPV4_SRC | IPV4_DST | IPV4_TOS | IPV4_TTL | IPV4_PROTO)
ICE_FDIR_INSET_ETH_IPV4_UDP    (ETH_IPV4 | UDP_SRC | UDP_DST)
ICE_FDIR_INSET_ETH_IPV4_TCP    (ETH_IPV4 | TCP_SRC | TCP_DST)
...VXLAN, GTPU, ESP, AH, L2TPv3, PFCP, L2TPv2 variants...
```

**`ice_fdir_supported_pattern[]`** — ice_fdir_filter.c:137
- ~45 entries: `{pattern_array, outer_inset, inner_inset}`

| Function | Line | Purpose |
|---|---|---|
| `ice_fdir_prof_alloc` | 204 | Allocates per-ptype FDIR HW profile array |
| `ice_fdir_counter_init` | 286 | Initializes counter pool and free list |
| `ice_fdir_counter_alloc` | 352 | Allocates a counter (shared or exclusive) |
| `ice_fdir_counter_free` | 404 | Frees a counter |
| `ice_fdir_init_filter_list` | 418 | Creates hash table via `rte_hash_create` for fast filter lookup |
| `ice_fdir_setup` | 483 | **Full FDIR init**: creates CTRL VSI, init filter list/counters, setup Tx/Rx, start queues, bind IRQs, reserve programming packet memzone, alloc profiles |
| `ice_fdir_teardown` | 670 | **Full cleanup**: stops queues, frees all profiles, releases counters/filters |
| `ice_fdir_cur_prof_conflict` | 716 | Checks if new filter conflicts with existing profile on same ptype |
| `ice_fdir_cross_prof_conflict` | 779 | Checks cross-ptype profile conflicts |
| `ice_fdir_hw_tbl_conf` | 888 | Configures HW flow table: adds profile + entries for main + ctrl VSI |
| `ice_fdir_input_set_parse` | 960 | Maps `ICE_INSET_*` flags → `ice_flow_field` enum values |
| `ice_fdir_parse` | 2792 | **Top-level parse**: searches pattern, parses pattern + action, validates input set |

Engine/parser registration:
```
ice_fdir_engine              (type=ICE_FLOW_ENGINE_FDIR)             ice_fdir_filter.c
ice_fdir_parser              (stage=ICE_FLOW_STAGE_DISTRIBUTOR)      ice_fdir_filter.c
RTE_INIT(ice_fdir_engine_init)                                       ice_fdir_filter.c
```

### 5.5 Switch Engine

**File:** `ice_switch_filter.c`

**`ice_switch_supported_pattern[]`** — ice_switch_filter.c:206
- ~60+ entries mapping patterns to input sets

| Function | Line | Purpose |
|---|---|---|
| `ice_switch_create` | 290 | Calls `ice_add_adv_rule` to add advanced switch rule |
| `ice_switch_destroy` | 384 | Calls `ice_rem_adv_rule_by_id` |
| `ice_switch_parse_pattern` | 432 | Builds `ice_adv_lkup_elem` list from rte_flow items |
| `ice_switch_redirect` | 1908 | Handles VSI change: removes old rule, replays with new VSI number |

Engine/parser registration:
```
ice_switch_engine              ice_switch_filter.c:2064  (type=ICE_FLOW_ENGINE_SWITCH)
ice_switch_parser              ice_switch_filter.c:2076  (stage=ICE_FLOW_STAGE_DISTRIBUTOR)
RTE_INIT(ice_sw_engine_init)   ice_switch_filter.c:2085
```

### 5.6 RSS/Hash Engine

**File:** `ice_hash.c`

RSS hash configuration templates (ice_hash.c:115-392):
- `ipv4_tmplt`, `ipv4_udp_tmplt`, `ipv4_tcp_tmplt`, `ipv4_sctp_tmplt`,
  `ipv6_*_tmplt`, `pppoe_*_tmplt`, `gtpu_*_tmplt`, `esp_tmplt`, `ah_tmplt`,
  `l2tpv3_tmplt`, `pfcp_tmplt`, `l2tpv2_*_tmplt`, `empty_tmplt`
- Each template is `struct ice_proto_hdr[]`

**`ice_hash_pattern_list[]`** — ice_hash.c:514
- ~70+ entries: `{pattern_array, rss_types, hash_cfg_template}`

| Function | Line | Purpose |
|---|---|---|
| `ice_hash_init` | 611 | No-op (hash engine has no persistent state) |
| `ice_hash_parse_pattern` | 617 | Parses pattern items, sets phint flags (VLAN, PPPOE, GTPU_EH, etc.) |
| `ice_hash_parse_raw_pattern` | 663 | Handles RAW pattern type using `ice_parser` for raw byte matching |
| `ice_refine_hash_cfg_l234` | 764 | **Core hash config builder**: maps RSS type flags → protocol header field selections; handles SRC_ONLY/DST_ONLY, symmetric hash, IPv6 prefix lengths, checksum-based hashing |
| `ice_refine_proto_hdrs_by_pattern` | 971 | Adds protocol headers based on pattern hints |
| `ice_hash_parse_action` | ~1095 | Validates RSS action, checks hash function (TOEPLITZ/SIMPLE_XOR/SYMMETRIC_TOEPLITZ) |
| `ice_hash_parse_pattern_action` | 1183 | Top-level hash parse: searches pattern, parses pattern + action, refines config |
| `ice_hash_add_raw_cfg` | 1246 | Adds raw RSS profile using `ice_parser` subsystem |

Engine/parser registration:
```
ice_hash_engine              ice_hash.c:586   (type=ICE_FLOW_ENGINE_HASH)
ice_hash_parser              ice_hash.c:596   (stage=ICE_FLOW_STAGE_RSS)
RTE_INIT(ice_hash_engine_init)  ice_hash.c:604
```

### 5.7 ACL Engine

**File:** `ice_acl_filter.c`

**`ice_acl_supported_pattern[]`** — ice_acl_filter.c:52
- Patterns: ETH_IPV4, ETH_IPV4_UDP, ETH_IPV4_TCP, ETH_IPV4_SCTP

| Function | Line | Purpose |
|---|---|---|
| `ice_acl_prof_alloc` | 60 | Allocates per-ptype ACL profile array |
| `ice_acl_setup` | 102 | Creates ACL table and scenario via `ice_acl_create_tbl`/`ice_acl_create_scen` |
| `ice_acl_prof_init` | 218 | Creates flow profiles for IPv4/UDP/TCP/SCTP, associates with VSIs |
| `ice_acl_set_input_set` | 334 | Copies filter input fields to `ice_fdir_fltr` struct |
| `ice_acl_hw_set_conf` | 434 | Writes ACL rule to HW slot |
| `ice_acl_create_filter` | 502 | Full ACL rule creation: allocates slot, configures HW, adds flow entry |
| `ice_acl_parse` | 968 | Top-level ACL parse: pattern matching, input set validation |
| `ice_acl_init` | 1046 | **Full ACL init**: alloc profs, setup table, init bitmap, init profiles |
| `ice_acl_uninit` | 1086 | Full ACL cleanup |

Engine/parser registration:
```
ice_acl_engine               ice_acl_filter.c:1095  (type=ICE_FLOW_ENGINE_ACL)
ice_acl_parser               ice_acl_filter.c:1107  (stage=ICE_FLOW_STAGE_PERMISSION)
RTE_INIT(ice_acl_engine_init)  ice_acl_filter.c:1114
```

---

## 6. DCF (Device Control Forwarding)

DCF allows a trusted VF to act as a "Device Control Forwarding" proxy, managing
switch rules and bandwidth allocation on behalf of other VFs. Communication with the
PF uses virtchnl (virtual channel) messages rather than direct HW register access.

### 6.1 DCF Data Structures

**`struct dcf_virtchnl_cmd`** — ice_dcf.h:24
- Fields: `v_op` (virtchnl opcode), `v_ret`, `req_msg`/`req_msglen`,
  `rsp_msgbuf`/`rsp_buflen`/`rsp_msglen`, `pending` flag

**`struct ice_dcf_hw`** — ice_dcf.h:99
- Fields: `avf` (iavf_hw), `aq_msg_queue`/`cmd_queue` (virtchnl command queues),
  `vc_event_msg_cb` (event callback), `vf_res`/`vsi_res` (VF/VSI resource descriptors),
  `vf_vsi_map`/`num_vfs`, `pf_vsi_map`, `resetting` flag, `tm_conf`, `ets_config`,
  `rss_key`/`rss_lut`/`rss_hf`

**`struct ice_dcf_adapter`** — ice_dcf_ethdev.h:32
- Fields: `parent` (ice_adapter), `real_hw` (ice_dcf_hw), `mc_addrs`/`mc_addrs_num`,
  `num_reprs`, `repr_infos`, `txtime`

**`struct ice_dcf_vf_repr`** — ice_dcf_ethdev.h:58
- Fields: `dcf_eth_dev` (DCF parent ethdev), `vf_id`, `mac_addr`,
  `outer_vlan_info`, `dcf_valid` flag

**`struct ice_dcf_tm_node`** — ice_dcf.h:50
- Fields: `node_type` (PORT/TC/VF), `tm_id`, `priority`, `weight`,
  `shaper_profile`, `tc_bw`, `parent`, `reference_count`

**`struct ice_dcf_tm_conf`** — ice_dcf.h:73
- Fields: `shaper_profile_list`, `tc_list`, `vf_list`, `committed` flag,
  `nb_tc_node`/`nb_vf_node` counts

### 6.2 DCF Core

**File:** `ice_dcf.c`

| Function | Line | Purpose |
|---|---|---|
| `ice_dcf_send_cmd_req_no_irq` | 165 | Sends virtchnl message without IRQ |
| `ice_dcf_recv_cmd_rsp_no_irq` | 173 | Receives virtchnl response without IRQ |
| `ice_dcf_execute_virtchnl_cmd` | 554 | Synchronous virtchnl command execution |
| `ice_dcf_send_aq_cmd` | 596 | Sends admin queue command via DCF virtchnl proxy |
| `ice_dcf_init_check_api_version` | 304 | Negotiates virtchnl API version with PF |
| `ice_dcf_get_vf_resource` | 355 | Gets VF resource descriptors from PF |
| `ice_dcf_get_vf_vsi_map` | 401 | Gets VF→VSI mapping from PF |
| `ice_dcf_mode_disable` | 461 | Disables DCF mode via virtchnl |
| `ice_dcf_init_hw` | 739 | **Full DCF HW init**: checks API version, negotiates capabilities (DCF, RSS, ADV_RSS, VLAN_V2), gets VF resources, maps VF→VSI, configures RXDID, IRQs |
| `ice_dcf_uninit_hw` | 874 | Full DCF cleanup: disables mode, destroys queues |
| `ice_dcf_init_rss` | 1101 | Initializes RSS (random key, default LUT, hash programs) |
| `ice_dcf_configure_queues` | 1176 | Configures Rx/Tx queues via VIRTCHNL_OP_CONFIG_VSI_QUEUES |
| `ice_dcf_config_irq_map` | 1259 | Maps queues to interrupt vectors via VIRTCHNL_OP_CONFIG_IRQ_MAP |
| `ice_dcf_switch_queue` | 1297 | Enables/disables individual queues via VIRTCHNL_OP_ENABLE/DISABLE_QUEUES |
| `ice_dcf_query_stats` | 1357 | Queries VF stats via VIRTCHNL_OP_GET_STATS |
| `ice_dcf_add_del_all_mac_addr` | 1384 | Adds/removes all MAC addresses via VIRTCHNL_OP_ADD/DEL_ETH_ADDR |

### 6.3 DCF Ethdev

**File:** `ice_dcf_ethdev.c`

PCI registration:
```
rte_ice_dcf_pmd                          ice_dcf_ethdev.c:2143
RTE_PMD_REGISTER_PCI(net_ice_dcf, ...)   ice_dcf_ethdev.c:2153
eth_ice_dcf_pci_probe                    ice_dcf_ethdev.c:2030   (creates DCF ethdev + VF representors)
```

**`ice_dcf_eth_dev_ops`** — ice_dcf_ethdev.c:1883
- ~45 callbacks: configure, start, stop, close, info_get, link_update, stats, RSS, promisc, MAC, VLAN

| Function | Line | Purpose |
|---|---|---|
| `ice_dcf_dev_init` | 1931 | **Main DCF init**: inits HW, inits parent adapter, sets dev_ops |
| `ice_dcf_dev_uninit` | 1968 | Cleanup |
| `ice_dcf_dev_configure` | 702 | Validates config |
| `ice_dcf_dev_start` | 550 | Configures queues, enables queues, sets up RSS, configures IRQ map, sets Rx/Tx burst functions |
| `ice_dcf_dev_stop` | 666 | Disables all queues |
| `ice_dcf_dev_info_get` | 717 | Returns DCF device capabilities |
| `ice_dcf_recv_pkts` | 93 | Stub Rx burst (calls `ci_recv_pkts` from iavf common) |
| `ice_dcf_xmit_pkts` | 101 | Stub Tx burst (calls `ci_xmit_pkts` from iavf common) |

### 6.4 DCF Parent Adapter

**File:** `ice_dcf_parent.c`

| Function | Line | Purpose |
|---|---|---|
| `ice_dcf_update_vsi_ctx` | 25 | Updates VSI context array with VF→VSI mapping |
| `ice_dcf_update_vf_vsi_map` | 79 | Refreshes full VF→VSI map |
| `ice_dcf_update_pf_vsi_map` | 89 | Refreshes PF→VSI map |
| `ice_dcf_vsi_update_service_handler` | 118 | Thread handler for VSI reset events: re-queries map, redirects flows |
| `ice_dcf_handle_pf_event_msg` | 231 | Handles PF events: RESET_IMPENDING, LINK_CHANGE, DCF_VSI_MAP_UPDATE |
| `ice_dcf_query_port_ets` | 284 | Queries ETS config from PF |
| `ice_dcf_init_parent_hw` | 307 | Initializes parent `ice_hw`: sets up AQ proxy via DCF, calls `ice_init_hw` |
| `ice_dcf_uninit_parent_hw` | 389 | Uninits parent HW |
| `ice_dcf_load_pkg` | 404 | Loads DDP package for parent (same as PF) |
| `ice_dcf_init_parent_adapter` | 427 | **Full parent init**: init parent HW, load DDP, setup flow subsystem |
| `ice_dcf_uninit_parent_adapter` | 513 | Full parent cleanup |

### 6.5 DCF Scheduler/TM

**File:** `ice_dcf_sched.c`

**`ice_dcf_tm_ops`** — ice_dcf_sched.c:29
- Callbacks: `node_type_get`, `capabilities_get`, `shaper_profile_add/delete`,
  `node_add/delete`, `hierarchy_commit`, `level_capabilities_get`

| Function | Line | Purpose |
|---|---|---|
| `ice_dcf_tm_conf_init` | 41 | Initializes TM config (shaper/TC/VF lists) |
| `ice_dcf_tm_conf_uninit` | 59 | Frees all TM config |
| `ice_dcf_node_add` | 232 | Adds TM node (port→TC→VF hierarchy) |
| `ice_dcf_node_delete` | 401 | Deletes TM node |
| `ice_dcf_set_vf_bw` | 567 | Sets VF bandwidth via `VIRTCHNL_OP_DCF_CONFIG_BW` |
| `ice_dcf_validate_tc_bw` | 586 | Validates TC bandwidth sum = 100% |
| `ice_dcf_hierarchy_commit` | 745 | **Full commit**: validates TC bandwidth, sets BW per VF |

### 6.6 DCF VF Representor

**File:** `ice_dcf_vf_representor.c`

**`ice_dcf_vf_repr_dev_ops`** — ice_dcf_vf_representor.c:410
- Callbacks: configure, start, stop, close, info_get, stats, MAC ops, VLAN ops

| Function | Line | Purpose |
|---|---|---|
| `ice_dcf_vf_repr_init` | 429 | Initializes VF representor: gets MAC from DCF, sets dev_ops |
| `ice_dcf_vf_repr_uninit` | 459 | Cleanup |
| VLAN offload | ~300-400 | Uses `VIRTCHNL_OP_DCF_VLAN_OFFLOAD` for VLAN operations on behalf of VFs |

---

## 7. Traffic Management

**File:** `ice_tm.c`

The ICE PMD supports configurable TM hierarchy depth via the `tm_exposed_levels`
devarg (3 or 4 levels):
- **3-level (default)**: PORT → TC → QUEUE
- **4-level**: PORT → TC → QUEUE_GROUP → QUEUE

Hidden layers between exposed levels are managed automatically by the driver.

**`ice_tm_ops`** — ice_tm.c:35
- Callbacks: `node_type_get`, `capabilities_get`, `shaper_profile_add/delete`,
  `node_add/delete`, `hierarchy_commit`, `level_capabilities_get`, `node_capabilities_get`

| Function | Line | Purpose |
|---|---|---|
| `ice_tm_conf_init` | 46 | Initializes TM config: creates TAILQ lists for shaper profiles and nodes at each level |
| `ice_tm_conf_uninit` | 71 | Frees all TM config |
| `ice_node_param_check` | 87 | Validates node parameters (weight, priority, shaper) |
| `find_node` | 183 | Searches for TM node by ID across all levels |
| `ice_shaper_profile_add` | 329 | Creates shaper profile with CIR/PIR rates and burst sizes |
| `ice_shaper_profile_del` | 368 | Deletes shaper profile (fails if in use) |
| `ice_tm_node_add` | 400 | **Adds TM node**: validates parent, checks level constraints (1 port, up to 8 TCs, queue groups, queues ≤ nb_tx_queues) |
| `ice_tm_node_delete` | 537 | Deletes TM node (fails if has children) |
| `ice_set_node_rate` | 590 | Programs rate limit on HW scheduler node via `ice_sched_set_node_bw_lmt` (MIN_BW, MAX_BW, SHARED_BW) |
| `ice_cfg_hw_node` | 635 | Configures HW node: sets priority, weight, rate |
| `ice_tm_setup_txq_node` | 678 | Moves Tx queue node under correct parent in scheduler tree via `ice_aq_move_recfg_lan_txq` |
| `commit_new_hierarchy` | 809 | Commits new hierarchy: configures TC nodes, queue group nodes, moves queue nodes |
| `ice_hierarchy_commit` | 862 | **Top-level commit**: validates hierarchy, calls `commit_new_hierarchy`, sets `committed` flag |

---

## 8. Diagnostics

### 8.1 Dump Functions

**File:** `ice_diagnose.c`

| Function | Line | Purpose |
|---|---|---|
| `ice_dump_pkg` | 344 | Dumps DDP package info (device ID, tracks, sections, labels) to buffer |
| `rte_pmd_ice_dump_package` | 414 | **Public API**: dumps DDP package to file |
| `ice_dump_switch` | 439 | Dumps switch recipe info (recipe IDs, field vectors, masks) to buffer |
| `rte_pmd_ice_dump_switch` | 503 | **Public API**: dumps switch config to file |
| `print_rl_profile` | 516 | Prints rate limiter profile details (CIR/EIR/SRL rates) |
| `print_node` | 594 | Prints single scheduler node (TEID, parent, children, BW, RL profiles) |
| `query_node_recursive` | 767 | Recursively walks scheduler tree, printing each node |
| `rte_pmd_ice_dump_txsched` | 806 | **Public API**: dumps entire TX scheduler tree in Graphviz DOT format (brief or detail mode) |

### 8.2 Testpmd Commands

**File:** `ice_testpmd.c`

| Command | Line | Purpose |
|---|---|---|
| `cmd_ddp_dump` | 70 | `"ddp dump <port_id> <config_path>"` — Dumps DDP package config |
| `cmd_ddp_dump_switch_parsed` | 103 | `"ddp dump switch <port_id> <config_path>"` — Dumps switch recipes |
| `cmd_txsched_dump_parsed` | 173 | `"txsched dump <port_id> <brief\|detail> <config_path>"` — Dumps TX scheduler tree |
| `ice_cmds[]` | 209 | Table of testpmd driver commands |
| `TESTPMD_ADD_DRIVER_COMMANDS(ice_cmds)` | 233 | Registers commands with testpmd |

### 8.3 Logging

**File:** `ice_logs.h`

```
extern int ice_logtype_init      ice_logs.h:10
extern int ice_logtype_driver    ice_logs.h:11
PMD_INIT_LOG(level, ...)         ice_logs.h:19   (ice_logtype_init)
PMD_DRV_LOG_RAW(level, ...)      ice_logs.h:23   (ice_logtype_driver)
PMD_DRV_LOG(level, ...)          ice_logs.h:28   (adds newline)
PMD_RX_LOG(level, ...)           ice_logs.h:33   (ice_logtype_driver, Rx path)
PMD_TX_LOG(level, ...)           ice_logs.h:37   (ice_logtype_driver, Tx path)
```

---

## 9. Base Directory Survey

73 files in `base/`. These are shared with the Linux kernel `ice` driver.

### 9.1 File Inventory

**Core HW types and API:**
- `ice_type.h` (1758 lines) — Master type definitions
- `ice_common.h` (350 lines) / `ice_common.c` — Core HW API
- `ice_osdep.h` (432 lines) — DPDK OS abstraction layer
- `ice_hw_autogen.h` — Auto-generated register offset definitions
- `ice_devids.h` — PCI device ID table

**Descriptors and queue contexts:**
- `ice_lan_tx_rx.h` (2545 lines) — All Rx/Tx descriptor formats, queue context structures

**Admin queue (control path):**
- `ice_adminq_cmd.h` (3676 lines) — All AQ command structures and opcodes
- `ice_controlq.h` / `ice_controlq.c` — Control queue implementation

**Scheduler:**
- `ice_sched.h` (276 lines) / `ice_sched.c` — TX scheduler tree management

**Flow director:**
- `ice_fdir.h` (368 lines) / `ice_fdir.c` — Low-level FDIR HW programming

**DDP / Flex pipeline:**
- `ice_flex_type.h` / `ice_flex_pipe.h` / `ice_flex_pipe.c` — DDP package parsing and flex pipeline
- `ice_ddp.h` / `ice_ddp.c` — DDP package download

**Switch:**
- `ice_switch.h` / `ice_switch.c` — Switch rule programming (advanced rules, recipes)

**Flow (RSS/FDIR profiles):**
- `ice_flow.h` / `ice_flow.c` — Flow profile management for RSS and FDIR

**ACL:**
- `ice_acl.h` / `ice_acl.c` — ACL table/scenario management

**Protocol parser:**
- `ice_parser.h` / `ice_parser.c` + `ice_parser_rt.h`/`.c`, `ice_bst_tcam.h`/`.c`,
  `ice_imem.h`/`.c`, `ice_metainit.h`/`.c`, `ice_pg_cam.h`/`.c`, `ice_mk_grp.h`/`.c`,
  `ice_ptype_mk.h`/`.c`, `ice_proto_grp.h`/`.c`, `ice_alu.h`/`.c`, `ice_dvm.c`

**Other subsystems:**
- `ice_ptp_hw.h` / `ice_ptp_hw.c` — PTP/1588 timestamp programming
- `ice_dcb.h` / `ice_dcb.c` — DCB/LLDP/ETS programming
- `ice_nvm.h` / `ice_nvm.c` — NVM (EEPROM/flash) access
- `ice_vlan_mode.h` / `ice_vlan_mode.c` — SVM/DVM VLAN mode management
- `ice_vf_mbx.h` / `ice_vf_mbx.c` — VF mailbox message validation
- `ice_fwlog.h` / `ice_fwlog.c` — FW logging support

### 9.2 ice_type.h — Key Structures

**`struct ice_hw`** — base/ice_type.h:1305

The master HW state structure. Key fields:

| Field | Purpose |
|---|---|
| `hw_addr` | Mapped BAR address |
| `back` | Opaque back-pointer to adapter |
| `layer_info[]` | Scheduler layer config |
| `num_tx_sched_layers` / `num_tx_sched_phys_layers` | Scheduler topology |
| `max_children[]` | Per-layer max children |
| `port_info` | Pointer to `ice_port_info` |
| `rl_profiles` | CIR/EIR/SRL rate limiter profile lists |
| `psm_clk_freq` | Scheduler clock frequency |
| `pf_id`, `port_num` | PF/port identification |
| `bus` | `ice_bus_info` (PCI domain/bus/dev/func) |
| `vsi_ctx[]` | Per-VSI context array (max 768) |
| `flash` | `ice_flash_info` (NVM banks, sizes) |
| `dev_caps`, `func_caps` | HW capabilities |
| `adminq`, `sbq`, `mailboxq` | Control queues |
| `aq_send_cmd_fn` | Function pointer for AQ command dispatch |
| `api_branch/maj/min/patch` | API version |
| `fw_build/maj/min/patch` | FW version |
| `active_pkg_ver`, `active_pkg_name[]` | DDP package info |
| `blk[]` | Per-block HW tables (flow/RSS/ACL/PE) |
| `fdir_active_fltr`, `fdir_fltr_list_head` | FDIR state |
| `dvm_ena` | Double VLAN mode enabled |

**`struct ice_port_info`** — base/ice_type.h:1255
- Fields: `root` (root sched node), `hw` (back pointer), `lport` (logical port),
  `fc` (flow control), `mac` (MAC info), `phy` (PHY info), `sched_lock`,
  `qos_cfg` (local/remote DCB), `tc_node[]` (per-TC scheduler nodes), `is_vf`

**`struct ice_sched_node`** — base/ice_type.h:1039
- Fields: `parent`, `first_child`, `sibling`, `children[]`, `num_children`,
  `info` (ice_aqc_txsched_elem_data: TEID, parent_teid, CIR/EIR/generic),
  `agg_id`, `vsi_handle`, `tx_sched_layer`, `tc_num`, `owner` (LAN/RDMA)

**`struct ice_hw_common_caps`** — base/ice_type.h:657
- Fields: `valid_functions`, `rss_table_size`, `rss_table_entry_width`,
  `num_rxq`, `num_txq`, `maxtc`, `msix_vector_first_id`/`last_id`,
  `max_mtu`, `dcb`, `ieee_1588`

**`struct ice_hw_dev_caps`** — base/ice_type.h:856
- Fields: `common_cap`, `num_vfs_exposed`, `vf_base_id`,
  `num_vsi_allocd_to_host`, `num_flow_director_fltr`

**`struct ice_eth_stats`** — base/ice_type.h:1480
- Fields: `rx_bytes`, `rx_unicast`, `rx_multicast`, `rx_broadcast`, `rx_discards`,
  `rx_unknown_protocol`, `tx_bytes`, `tx_unicast`, `tx_multicast`, `tx_broadcast`,
  `tx_discards`, `tx_errors`

**`struct ice_hw_port_stats`** — base/ice_type.h:1508
- Extends `ice_eth_stats` with: `crc_errors`, `illegal_bytes`, `mac_local_faults`,
  `mac_remote_faults`, `link_xon_rx/tx`, `link_xoff_rx/tx`, `rx_size_64/127/.../1522/big`,
  `tx_size_*`, `rx_jabber`, `rx_undersize`, `rx_fragments`, `rx_oversize`, `rx_len_errors`

### 9.3 ice_common.h — Key API Declarations

**HW Lifecycle:**
```
ice_init_hw(ice_hw *)                       base/ice_common.h:24
ice_deinit_hw(ice_hw *)                     base/ice_common.h:25
ice_check_reset(ice_hw *)                   base/ice_common.h:26
ice_reset(ice_hw *, enum ice_reset_req)     base/ice_common.h:27
```

**Queue Programming:**
```
ice_write_rxq_ctx(ice_hw *, ice_rlan_ctx *, u32 rxq_index)   base/ice_common.h:~80
ice_read_rxq_ctx(ice_hw *, ice_rlan_ctx *, u32 rxq_index)    base/ice_common.h:~81
ice_clear_rxq_ctx(ice_hw *, u32 rxq_index)                   base/ice_common.h:~82
```

**Tx Scheduler Queue Management:**
```
ice_ena_vsi_txq(port_info, vsi_handle, tc, tx_qgrp, ...)     base/ice_common.h:~200
ice_dis_vsi_txq(port_info, vsi_handle, tc, num_queues, ...)   base/ice_common.h:~205
ice_cfg_vsi_lan(port_info, vsi_handle, tc_bitmap, max_lanqs)  base/ice_common.h:~210
ice_aq_add_lan_txq(hw, num_qgrps, buf, buf_size, cd)         base/ice_common.h:~195
ice_aq_move_recfg_lan_txq(hw, num_qs, ...)                    base/ice_common.h:~198
```

**PHY/Link:**
```
ice_aq_get_phy_caps(port_info, qualified, report_mode, ...)   base/ice_common.h:~140
ice_aq_set_phy_cfg(hw, port_info, cfg, cd)                    base/ice_common.h:~145
ice_cfg_phy_fec(port_info, fec_mode)                          base/ice_common.h:~150
ice_set_fc(port_info, fc_on_pause, fc_aq_failures)            base/ice_common.h:~155
ice_aq_get_link_info(port_info, enable_lse, link, cd)         base/ice_common.h:~160
ice_aq_set_link_restart_an(port_info, enable_link, cd)        base/ice_common.h:~165
```

**RSS:**
```
ice_aq_set_rss_key(hw, vsi_id, key)       base/ice_common.h:~120
ice_aq_get_rss_key(hw, vsi_id, key)       base/ice_common.h:~121
ice_aq_set_rss_lut(hw, params)            base/ice_common.h:~125
ice_aq_get_rss_lut(hw, params)            base/ice_common.h:~126
```

**Stats:**
```
ice_stat_update40(hw, reg, prev_stat_loaded, cur_stat)        base/ice_common.h:~290
ice_stat_update32(hw, reg, prev_stat_loaded, cur_stat)        base/ice_common.h:~295
```

**HW Type Checks:**
```
ice_is_e810(ice_hw *)        base/ice_common.h:~320
ice_is_e830(ice_hw *)        base/ice_common.h:~325
ice_is_e825c(ice_hw *)       base/ice_common.h:~330
ice_is_e823(ice_hw *)        base/ice_common.h:~335
```

### 9.4 ice_osdep.h — OS Abstraction Layer

**Type Aliases:**
```
u8, u16, u32, u64, s8, s16, s32, s64      base/ice_osdep.h:~30-40
__le16, __le32, __le64 → rte_le16_t etc.   base/ice_osdep.h:~50
```

**Register Access:**
```
ICE_READ_REG(hw, reg)          → rte_read32(hw->hw_addr + reg)         base/ice_osdep.h:~105
ICE_WRITE_REG(hw, reg, val)    → rte_write32(val, hw->hw_addr + reg)   base/ice_osdep.h:~110
```

**DMA Memory:**
```
struct ice_dma_mem { void *va; rte_iova_t pa; size_t size; const void *zone; }
ice_alloc_dma_mem(hw, mem, size)    → rte_memzone_reserve_aligned       base/ice_osdep.h:~190
ice_free_dma_mem(hw, mem)           → rte_memzone_free                  base/ice_osdep.h:~230
```

**Memory Allocation:**
```
ice_malloc(hw, size)       → rte_zmalloc(NULL, size, 0)           base/ice_osdep.h:~250
ice_calloc(hw, cnt, size)  → rte_calloc(NULL, cnt, size, 0)       base/ice_osdep.h:~255
ice_memdup(hw, src, size)  → rte_memcpy(rte_zmalloc(...), ...)    base/ice_osdep.h:~280
ice_free(hw, ptr)          → rte_free(ptr)                        base/ice_osdep.h:~260
```

**Fences/Barriers:**
```
ice_memfence_read()    → rte_io_rmb()     base/ice_osdep.h:~300
ice_memfence_write()   → rte_io_wmb()     base/ice_osdep.h:~301
ice_wmb()              → rte_io_wmb()     base/ice_osdep.h:~305
```

**Locks:**
```
struct ice_lock { rte_spinlock_t spinlock; }   base/ice_osdep.h:~310
ice_init_lock(lock)    → rte_spinlock_init     base/ice_osdep.h:~315
ice_acquire_lock(lock) → rte_spinlock_lock     base/ice_osdep.h:~316
ice_release_lock(lock) → rte_spinlock_unlock   base/ice_osdep.h:~317
ice_destroy_lock(lock) → no-op                 base/ice_osdep.h:~318
```

**Delay:**
```
DELAY(x)                → rte_delay_us(x)                  base/ice_osdep.h:~120
ice_usec_delay(x, ...)  → rte_delay_us(x)                  base/ice_osdep.h:~121
ice_msec_delay(x, ...)  → rte_delay_us(1000 * (x))         base/ice_osdep.h:~122
```

### 9.5 ice_lan_tx_rx.h — Descriptor Quick Reference

| Structure | Line | Size | Purpose |
|---|---|---|---|
| `union ice_16byte_rx_desc` | 10 | 16B | Legacy Rx descriptor |
| `union ice_32byte_rx_desc` | 33 | 32B | Legacy 32-byte Rx descriptor |
| `struct ice_fltr_desc` | 69 | 32B | FDIR programming descriptor |
| `union ice_16b_rx_flex_desc` | 419 | 16B | Flex Rx descriptor (16-byte) |
| `union ice_32b_rx_flex_desc` | 443 | 32B | Flex Rx descriptor (32-byte, profile-specific) |
| `struct ice_rlan_ctx` | 948 | HW ctx | Rx LAN queue context |
| `struct ice_tx_desc` | 1005 | 16B | Tx data descriptor |
| `struct ice_tx_ctx_desc` | 1074 | 16B | Tx context descriptor (TSO/tunnel) |
| `struct ice_tlan_ctx` | 1164 | HW ctx | Tx LAN queue context |

### 9.6 ice_sched.h — Scheduler API

**Constants:**
```
ICE_SCHED_MIN_BW             500              (Kbps, minimum rate)        base/ice_sched.h:~30
ICE_SCHED_MAX_BW             100000000        (Kbps, 100Gbps max)        base/ice_sched.h:~31
ICE_SCHED_DFLT_BW            0xFFFFFFFF       (no limit)                 base/ice_sched.h:~32
ICE_SCHED_DFLT_BURST_SIZE    (15 * 1024)      (15KB default burst)       base/ice_sched.h:~35
```

**Key API:**
```
ice_sched_init_port(port_info)                                    base/ice_sched.h:~180
ice_sched_query_res_alloc(hw)                                     base/ice_sched.h:~182
ice_sched_set_node_bw_lmt(port_info, node, rl_type, bw)          base/ice_sched.h:~200
ice_sched_set_node_priority(port_info, node, priority)            base/ice_sched.h:~205
ice_sched_set_node_weight(port_info, node, weight)                base/ice_sched.h:~210
ice_sched_add_elems(hw, tc_node, parent, layer, num, ...)         base/ice_sched.h:~190
ice_sched_move_nodes(port_info, parent, num_items, list)          base/ice_sched.h:~195
ice_sched_cfg_vsi(port_info, vsi_handle, tc_bitmap, ...)          base/ice_sched.h:~230
ice_cfg_q_bw_lmt(port_info, vsi_handle, tc, q_handle, type, bw)  base/ice_sched.h:~240
ice_cfg_tc_node_bw_lmt(port_info, tc, type, bw)                  base/ice_sched.h:~245
ice_sched_query_elem(hw, node_teid, elem_data)                    base/ice_sched.h:~260
```

### 9.7 ice_fdir.h — FDIR Structures

**Constants:**
```
ICE_FDIR_MAX_FLTRS       16384    base/ice_fdir.h:~25
ICE_FDIR_TXQ_MAX_QGRPS  1        base/ice_fdir.h:~30
```

**`struct ice_fd_fltr_desc_ctx`** — base/ice_fdir.h:139
- FDIR programming descriptor context: `qindex`, `comp_q`, `comp_report`, `fd_space`,
  `cnt_index`, `cnt_ena`, `evict_ena`, `toq`, `toq_prio`, `dpu_recipe`, `drop`,
  `flex_val`, `flex_prio`, `dtype`, `pcmd`, `desc_prof_prio`, `desc_prof`,
  `swap`, `fdid_prio`, `fdid`, `inset_idx`

**`struct ice_fdir_v4`** — base/ice_fdir.h:173
- IPv4 match fields: `dst_ip`, `src_ip`, `l4_header` (src/dst port), `proto`, `tos`

**`struct ice_fdir_v6`** — base/ice_fdir.h:190
- IPv6 match fields: `dst_ip[4]`, `src_ip[4]`, `l4_header`, `proto`, `tc`

---

## 10. Build Configuration

**File:** `meson.build` (46 lines)

**Core sources** (lines 1-18):
```python
sources = files(
    'ice_acl_filter.c',
    'ice_diagnose.c',
    'ice_ethdev.c',
    'ice_fdir_filter.c',
    'ice_generic_flow.c',
    'ice_hash.c',
    'ice_rxtx.c',
    'ice_switch_filter.c',
    'ice_tm.c',
)
```

**Testpmd sources** (line 19):
```python
testpmd_sources = files('ice_testpmd.c')
```

**Conditional SIMD compilation** (lines 21-32):
- AVX2: `ice_rxtx_vec_avx2.c` compiled with `-march=core-avx2` if supported
- AVX512: `ice_rxtx_vec_avx512.c` compiled with `-march=skylake-avx512` and
  `-mprefer-vector-width=512` if supported

**DCF sources** (lines 34-42):
```python
# Conditionally compiled if dpdk_conf.has('RTE_NET_ICE_DCF')
dcf_sources = files(
    'ice_dcf.c',
    'ice_dcf_ethdev.c',
    'ice_dcf_parent.c',
    'ice_dcf_sched.c',
    'ice_dcf_vf_representor.c',
)
```

**Dependencies** (line 44):
```python
deps += ['net_iavf']    # DCF depends on iavf common code
```

---

## Appendix A: Inter-File Relationship Map

```
┌─────────────────────────────────────────────────────────────────────┐
│                          PCI PROBE                                   │
│  rte_ice_pmd → ice_pci_probe → ice_dev_init (ice_ethdev.c:2591)    │
│                    │                                                 │
│         ┌──────────┼──────────────┐                                 │
│         ▼          ▼              ▼                                  │
│    ice_init_hw   ice_load_pkg   ice_pf_setup                        │
│    (base/)       (DDP)          ├─ ice_setup_vsi                    │
│                                 ├─ ice_fdir_setup (ice_fdir_filter) │
│                                 ├─ ice_flow_init (ice_generic_flow) │
│                                 └─ ice_tm_conf_init (ice_tm)        │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                        DATA PATH                                     │
│  ice_dev_start (ice_ethdev.c:4371)                                  │
│    ├─ ice_tx_queue_start (ice_rxtx.c:786) → ice_ena_vsi_txq (base/)│
│    ├─ ice_rx_queue_start (ice_rxtx.c:654) → ice_program_hw_rx_queue│
│    ├─ ice_set_rx_function (ice_rxtx.c:3362)                        │
│    │     └─ selects: scalar / bulk_alloc / AVX2 / AVX512            │
│    │         ├─ ice_rxtx_vec_avx2.c                                 │
│    │         └─ ice_rxtx_vec_avx512.c                               │
│    └─ ice_set_tx_function (ice_rxtx.c:3704)                        │
│          └─ selects: scalar / simple / AVX2 / AVX512                │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                     FLOW/FILTER DISPATCH                             │
│  rte_flow_create → ice_flow_ops → ice_flow_create                   │
│    (ice_generic_flow.c:2516)                                        │
│    └─ ice_flow_process_filter (ice_generic_flow.c:2428)             │
│         ├─ [1] ice_hash_parser     (ice_hash.c)          → RSS     │
│         ├─ [2] ice_acl_parser      (ice_acl_filter.c)    → ACL     │
│         ├─ [3] ice_switch_parser   (ice_switch_filter.c) → Switch  │
│         └─ [4] ice_fdir_parser     (ice_fdir_filter.c)   → FDIR    │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                          DCF PATH                                    │
│  rte_ice_dcf_pmd → eth_ice_dcf_pci_probe                           │
│    ├─ ice_dcf_dev_init (ice_dcf_ethdev.c:1931)                     │
│    │    ├─ ice_dcf_init_hw (ice_dcf.c:739) [virtchnl to PF]        │
│    │    └─ ice_dcf_init_parent_adapter (ice_dcf_parent.c:427)      │
│    └─ creates VF representors (ice_dcf_vf_representor.c)            │
│                                                                      │
│  ice_dcf_dev_start → ice_dcf_configure_queues (virtchnl)            │
│                    → ice_dcf_init_rss (virtchnl)                    │
│                                                                      │
│  TM: ice_dcf_tm_ops (ice_dcf_sched.c) → virtchnl BW commands       │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                      TM / SCHEDULER                                  │
│  ice_tm_ops (ice_tm.c:35)                                           │
│    ├─ ice_tm_node_add → builds in-memory tree                       │
│    └─ ice_hierarchy_commit (ice_tm.c:862)                           │
│         ├─ ice_cfg_hw_node → ice_sched_set_node_bw_lmt (base/)     │
│         └─ ice_tm_setup_txq_node → ice_aq_move_recfg_lan_txq       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Appendix B: File Index

| File | Lines | Purpose |
|---|---|---|
| `ice_ethdev.c` | ~7700 | Main PMD: init, dev_ops, link, MAC/VLAN, stats, PTP, FEC |
| `ice_ethdev.h` | ~730 | All PMD structures, enums, defines |
| `ice_rxtx.c` | ~4400 | Rx/Tx queue setup, scalar burst functions, path selection, FDIR programming, ptype table |
| `ice_rxtx.h` | ~200 | Rx/Tx constants, offload masks, inline helpers |
| `ice_rxtx_vec_common.h` | ~140 | Common vector path eligibility checks |
| `ice_rxtx_vec_avx2.c` | ~960 | AVX2 Rx/Tx burst (8 descs/iteration with 256-bit regs) |
| `ice_rxtx_vec_avx512.c` | ~1000 | AVX512 Rx/Tx burst (8 descs/iteration with 512-bit regs) |
| `ice_generic_flow.c` | ~2700 | Flow framework: pattern arrays, dispatch, create/destroy |
| `ice_generic_flow.h` | ~580 | Flow engine types, parser types, input set masks |
| `ice_fdir_filter.c` | ~2900 | FDIR engine: setup, profiles, filter create/parse |
| `ice_switch_filter.c` | ~2100 | Switch engine: advanced rule programming |
| `ice_hash.c` | ~1300 | RSS/Hash engine: RSS type templates, hash config |
| `ice_acl_filter.c` | ~1120 | ACL engine: table setup, rule create |
| `ice_dcf.c` | ~1120 | DCF core: virtchnl commands, HW init, RSS, queue config |
| `ice_dcf.h` | ~130 | DCF data structures |
| `ice_dcf_ethdev.c` | ~2160 | DCF ethdev: PCI probe, dev_ops, init/start |
| `ice_dcf_ethdev.h` | ~70 | DCF adapter/repr structures |
| `ice_dcf_parent.c` | ~530 | DCF parent adapter: HW init, DDP load, flow setup |
| `ice_dcf_sched.c` | ~780 | DCF TM: BW allocation for VFs |
| `ice_dcf_vf_representor.c` | ~470 | DCF VF representor: per-VF dev_ops |
| `ice_tm.c` | ~900 | Traffic management: hierarchy build and commit |
| `ice_diagnose.c` | ~850 | DDP/switch/scheduler dump utilities |
| `ice_testpmd.c` | ~240 | Testpmd driver-specific commands |
| `ice_logs.h` | ~40 | Logging macros |
| `meson.build` | 46 | Build configuration |
| `base/` | 73 files | Shared base code (identical to Linux ice driver base) |
