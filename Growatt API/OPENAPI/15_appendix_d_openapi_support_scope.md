# Appendix D OpenAPI Supported Inverter Models

**Version**: v1.3

**Status**: Customer Integration Reference

**Purpose**: List inverter / PCE model ranges with confirmed Growatt public OpenAPI capabilities.

> **How to read:** Every row in this appendix is confirmed. A `✓` in the OpenAPI Support Status column means the row is confirmed. In capability columns, `✓` means supported and `!` means supported with model-specific field limitations; see the row notes for details.

---

## 1. Scope

- This appendix lists inverter / PCE model ranges confirmed for Growatt public OpenAPI integration.
- Support applies to the exact model range and constraints recorded in each row.
- It does not, by itself, confirm VPP readiness, DNSP enrollment, CEC compliance, or market-program eligibility.
- Customers should use this matrix together with the endpoint documentation and their onboarding confirmation.

---

## 2. Capability Legend

| Icon | Location | Meaning |
| :---: | :--- | :--- |
| `✓` | OpenAPI Support Status | The listed inverter / PCE model range is confirmed |
| `✓` | Capability column | The capability is supported |
| `!` | Capability column | Supported with model-specific field limitations; see the row notes |

Model names are shown as code labels, one model per line.

---

## 3. Supported Inverters, All-in-One Storage Systems and Dataloggers

This matrix contains 20 confirmed inverter / all-in-one ESS model groups. Check the constraints and notes for each group when determining deployment compatibility.

### 3.1 Inverters / PCE

#### 3.1.1 Residential Hybrid Inverters

| Reference ID | Series | Models | OpenAPI Support Status | OAuth2 Access | Device Info / Data | Dispatch | Readback Verification | Data Push | Constraints / Notes |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| INV-001 | SPH TL | `SPH 3000-6000TL BL` `SPH 3000-6000 TL BL-UP` `SPH 6000 TL US` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None |
| INV-002 | SPH TL-HU | `SPH 3000-6000TL HU` `SPH 3000-6000TL HUB` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None |
| INV-003 | SPH TL3-UP | `SPH 4000-10000TL3 BH` `SPH 4000-10000TL3 BH-UP` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None |
| INV-004 | SPH-HU | `SPH 8-10KTL-HU-US` `SPH 8-10KTL-HU-US(B)` `SPH 8-10KTL-HU` `SPH 12-18KTL-HU-US` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None |
| INV-005 | SPM-HU | `SPM 8-10KTL-HU(AU)` `SPM 6-10KTL-HU(EU)` `SPM 8-10KTL-HU(UK)` `SPM 3000-6000TL-HU` `SPM 3000-6000TL-HU(BR)` `SPM 3000-6000TL-HU2` `SPM 8-10KTL-HU2` `SPM 3000-6000TL-HU(IT)` `SPM 2500-6000TL-HU(EU)` `SPM 8-10KTL-HU(CL)` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None |

#### 3.1.2 Residential Battery-Ready Inverters

| Reference ID | Series | Models | OpenAPI Support Status | OAuth2 Access | Device Info / Data | Dispatch | Readback Verification | Data Push | Constraints / Notes |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| INV-006 | MIN-XH | `MIN 2500-6000TL-XH2` `MIN 2500-6000TL-XH/XE/XA` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None |
| INV-007 | MIN-XH US | `MIN 3000-11400TL-XH US` `MIN 3000-11400TL-XH2 US` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None |
| INV-008 | MIN-XH JP | `MIN 6000TL-XH-JP` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None |
| INV-009 | MOD-XH/MID-XH | `MOD 3-10KTL3-XH/BP` `MID 11-30KTL3-XH` `MID 8-15KTL3-XHL/JP` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None |
| INV-010 | MOD/MID-HU | `MOD 3-15KTL3-HU` `MID 33-50KTL3-HU` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None |

#### 3.1.3 Commercial and Industrial Storage Inverters

| Reference ID | Series | Models | OpenAPI Support Status | OAuth2 Access | Device Info / Data | Dispatch | Readback Verification | Data Push | Constraints / Notes |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| INV-011 | WIT | `WIT 4-15K-HU` `WIT 17-25K-HU` `WIT 4-25K-XHU` `WIT 29.9-50K-XHU` `WIT 50-100K-H/HE/HU/A/AE/AU` `WIT 125K-XHU` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None |
| INV-012 | WIS | `WIS 100K-AM` `WIS 125K-AM` `WIS 200-215K-AM-M` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None |
| INV-013 | MAX | `MAX 125K-XH` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None |

#### 3.1.4 Residential PV-only Inverters

| Reference ID | Series | Models | OpenAPI Support Status | OAuth2 Access | Device Info / Data | Dispatch | Readback Verification | Data Push | Constraints / Notes |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| INV-014 | MID-X | `MID 17-25KTL3-X` `MID 20-30KTL3-X2` `MID 25-30KTL3-X2 Pro/X2 Pro.E` `MID 33-50KTL3-X2/X2 Pro/X2 Pro.E` `MID 30-40KTL3-X` `MID 33-36KTL3-X(Pro.E)` `MID 36-60KTL3-X3` | ✓ | ✓ | ✓ | `enable_control` `export_limit` `active_power_derating_percentage` `active_power_percentage` | ✓ | ✓ | PV power control only |
| INV-015 | MOD-X | `MOD 3-15KTL3-X` `MOD 3-15KTL3-X2(Pro)` `MOD 12-20KTL3-X2` `MOD 12-20KTL3-X2(E)` `MOD 3-33KTL3-X3` | ✓ | ✓ | ✓ | `enable_control` `export_limit` `active_power_derating_percentage` `active_power_percentage` | ✓ | ✓ | PV power control only |
| INV-016 | MIC-X / MIN-X | `MIC 600-3300TL-X/X2/X2 Pro` `MIN 2500-6000TL-X/X2/X2 Pro/X2 Pro.E` | ✓ | ✓ | ✓ | `enable_control` `export_limit` `active_power_derating_percentage` `active_power_percentage` | ✓ | ✓ | PV power control only |
| INV-017 | MIN-X | `MIN 7-10KTL-X/X2/X2(E)` | ✓ | ✓ | ✓ | `enable_control` `export_limit` `active_power_derating_percentage` `active_power_percentage` | ✓ | ✓ | PV power control only |
| INV-018 | NEO | `NEO 2000M-X` `NEO 1600-2500M-X2` `NEO 600-1000M-X` `NEO 450-1000M-X US` `NEO 1200-1400M-X2-L` | ✓ | ✓ | ✓ | `enable_control` `export_limit` `active_power_derating_percentage` `active_power_percentage` | ✓ | ✓ | PV power control only |

**Unsupported settings**: `time_slot_charge_discharge`, `duration_and_power_charge_discharge`, `remote_charge_discharge_power`.

### 3.2 All-in-one Energy Storage

| Reference ID | Series | Models | OpenAPI Support Status | OAuth2 Access | Device Info / Data | Dispatch | Readback Verification | Data Push | Constraints / Notes |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AIO-001 | MINA | `MINA 3-10KTL-HU` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None |
| AIO-002 | MODA | `MODA 4-15KTL3 HU` `MODA 10-15KTL3 H` `MODA 10-15KTL3 HU` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None |

### 3.3 Dataloggers Supported for VPP Dispatch

| Datalogger model | VPP dispatch | Notes |
| :--- | :---: | :--- |
| `ShineWiLan-X2` | Supported | None |
| `ShineWiLan-X2 Pro` | Supported | None |
| `ShineWiLanLTE` | Supported | None |
| `GroHomeManager` | Supported | Requires firmware `8.0.9.5` or later |

---

## 4. Customer Compatibility Check

For a deployment-specific decision:

1. Confirm the assigned production service region and OAuth client.
2. Confirm the device appears in the authorized device list.
3. Record `model`, `communicationVersion`, `unifiedAPIver`, `deviceVersion`, and `datalogVersion` from `getDeviceInfo`. Check the datalogger model and firmware against section 3.3.
4. Treat model-dependent telemetry fields as optional.
5. Validate every required `setType` on the target model and read the value back before production dispatch.
6. Apply documented per-device rate limits.

See section 3.1.4 for the dispatch settings available on residential PV-only inverters.

## 5. Change Record

| Date | Change |
| :--- | :--- |
| `2026-12-24` | Added datalogger models and firmware requirements for VPP dispatch. |
| `2026-12-24` | Added five residential PV-only inverter groups (INV-014 through INV-018) and listed supported and unsupported dispatch settings. |
| `2026-11-30` | Added WIT, WIS and MAX commercial storage inverter groups and revised the WIT/WIS exclusions. |
| `2026-07-27` | 1) Expanded MODA series models; 2) Added VPP integration exclusions guidance |
| `2026-07-23` | Added VPP integration exclusion guidance: clarified SPA/WIT/WIS series and PV-only inverters do not support VPP dispatch |
| `2026-07-23` | Removed all SPA, WIT, WIS models; updated series names and renumbered INV references; count from 15 to 10 |
| `2026-07-22` | Published the inverter-only support matrix with compact status icons, SPA/SPH field-limitation indicators, and one-model-per-line labels |
| `2026-07-20` | Updated inverter / PCE entries from the DTC model register |

## Related Documentation

- [Device Authorization API](./04_api_device_auth.md)
- [Device Information Query API](./07_api_device_info.md)
- [Device Data Query API](./08_api_device_data.md)
- [Device Dispatch API](./05_api_device_dispatch.md)
- [Global Parameters](./10_global_params.md)
- [Appendix E API Rate Limiting](./16_api_rate_limiting.md)
