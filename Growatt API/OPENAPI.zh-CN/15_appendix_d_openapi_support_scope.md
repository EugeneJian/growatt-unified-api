# 附录 D OpenAPI 支持的逆变器型号

**版本**: v1.3

**状态**: 客户集成参考

**用途**: 列出已确认支持 Growatt 公开 OpenAPI 能力的逆变器 / PCE 型号范围。

> **阅读说明：** 本附录中的每一行均已确认。“OpenAPI 支持状态”列的 `✓` 表示该行已确认；具体能力列中的 `✓` 表示支持，`!` 表示支持但存在机型字段限制，详情见该行备注。

---

## 1. 适用范围

- 本附录列出已确认可接入 Growatt 公开 OpenAPI 的逆变器 / PCE 型号范围。
- 支持结论仅适用于每行记录的准确型号范围和限制条件。
- 本附录本身不等同于 VPP 可接入、DNSP 可注册、CEC 合规或市场项目准入。
- 客户应将本清单与接口文档及项目接入确认结果结合使用。

---

## 2. 图标说明

| 图标 | 所在位置 | 含义 |
| :---: | :--- | :--- |
| `✓` | OpenAPI 支持状态 | 所列逆变器 / PCE 型号范围已确认 |
| `✓` | 具体能力列 | 支持该能力 |
| `!` | 具体能力列 | 支持但存在机型字段限制，详情见该行备注 |

型号使用代码标签展示，每行一个型号。

---

## 3. 支持的逆变器、储能一体机及采集器

本清单包含 20 个已确认的逆变器及储能一体机型号分组。判断具体部署兼容性时，请同时查看各组的限制条件和备注。

### 3.1 逆变器 / PCE

#### 3.1.1 户用混合逆变器

| 清单编号 | 系列 | 型号 | OpenAPI 支持状态 | OAuth2 接入 | 设备信息 / 数据 | 下发调度 | 回读校验 | 数据推送 | 限制条件 / 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| INV-001 | SPH TL | `SPH 3000-6000TL BL` `SPH 3000-6000 TL BL-UP` `SPH 6000 TL US` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 无 |
| INV-002 | SPH TL-HU | `SPH 3000-6000TL HU` `SPH 3000-6000TL HUB` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 无 |
| INV-003 | SPH TL3-UP | `SPH 4000-10000TL3 BH` `SPH 4000-10000TL3 BH-UP` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 无 |
| INV-004 | SPH-HU | `SPH 8-10KTL-HU-US` `SPH 8-10KTL-HU-US(B)` `SPH 8-10KTL-HU` `SPH 12-18KTL-HU-US` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 无 |
| INV-005 | SPM-HU | `SPM 8-10KTL-HU(AU)` `SPM 6-10KTL-HU(EU)` `SPM 8-10KTL-HU(UK)` `SPM 3000-6000TL-HU` `SPM 3000-6000TL-HU(BR)` `SPM 3000-6000TL-HU2` `SPM 8-10KTL-HU2` `SPM 3000-6000TL-HU(IT)` `SPM 2500-6000TL-HU(EU)` `SPM 8-10KTL-HU(CL)` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 无 |

#### 3.1.2 户用预备储能逆变器

| 清单编号 | 系列 | 型号 | OpenAPI 支持状态 | OAuth2 接入 | 设备信息 / 数据 | 下发调度 | 回读校验 | 数据推送 | 限制条件 / 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| INV-006 | MIN-XH | `MIN 2500-6000TL-XH2` `MIN 2500-6000TL-XH/XE/XA` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 无 |
| INV-007 | MIN-XH US | `MIN 3000-11400TL-XH US` `MIN 3000-11400TL-XH2 US` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 无 |
| INV-008 | MIN-XH JP | `MIN 6000TL-XH-JP` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 无 |
| INV-009 | MOD-XH/MID-XH | `MOD 3-10KTL3-XH/BP` `MID 11-30KTL3-XH` `MID 8-15KTL3-XHL/JP` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 无 |
| INV-010 | MOD/MID-HU | `MOD 3-15KTL3-HU` `MID 33-50KTL3-HU` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 无 |

#### 3.1.3 工商业储能逆变器

| 清单编号 | 系列 | 型号 | OpenAPI 支持状态 | OAuth2 接入 | 设备信息 / 数据 | 下发调度 | 回读校验 | 数据推送 | 限制条件 / 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| INV-011 | WIT | `WIT 4-15K-HU` `WIT 17-25K-HU` `WIT 4-25K-XHU` `WIT 29.9-50K-XHU` `WIT 50-100K-H/HE/HU/A/AE/AU` `WIT 125K-XHU` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 无 |
| INV-012 | WIS | `WIS 100K-AM` `WIS 125K-AM` `WIS 200-215K-AM-M` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 无 |
| INV-013 | MAX | `MAX 125K-XH` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 无 |

#### 3.1.4 户用纯光伏逆变器

| 清单编号 | 系列 | 型号 | OpenAPI 支持状态 | OAuth2 接入 | 设备信息 / 数据 | 下发调度 | 回读校验 | 数据推送 | 限制条件 / 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| INV-014 | MID-X | `MID 17-25KTL3-X` `MID 20-30KTL3-X2` `MID 25-30KTL3-X2 Pro/X2 Pro.E` `MID 33-50KTL3-X2/X2 Pro/X2 Pro.E` `MID 30-40KTL3-X` `MID 33-36KTL3-X(Pro.E)` `MID 36-60KTL3-X3` | ✓ | ✓ | ✓ | `enable_control` `export_limit` `active_power_derating_percentage` `active_power_percentage` | ✓ | ✓ | 仅限光伏功率控制 |
| INV-015 | MOD-X | `MOD 3-15KTL3-X` `MOD 3-15KTL3-X2(Pro)` `MOD 12-20KTL3-X2` `MOD 12-20KTL3-X2(E)` `MOD 3-33KTL3-X3` | ✓ | ✓ | ✓ | `enable_control` `export_limit` `active_power_derating_percentage` `active_power_percentage` | ✓ | ✓ | 仅限光伏功率控制 |
| INV-016 | MIC-X / MIN-X | `MIC 600-3300TL-X/X2/X2 Pro` `MIN 2500-6000TL-X/X2/X2 Pro/X2 Pro.E` | ✓ | ✓ | ✓ | `enable_control` `export_limit` `active_power_derating_percentage` `active_power_percentage` | ✓ | ✓ | 仅限光伏功率控制 |
| INV-017 | MIN-X | `MIN 7-10KTL-X/X2/X2(E)` | ✓ | ✓ | ✓ | `enable_control` `export_limit` `active_power_derating_percentage` `active_power_percentage` | ✓ | ✓ | 仅限光伏功率控制 |
| INV-018 | NEO | `NEO 2000M-X` `NEO 1600-2500M-X2` `NEO 600-1000M-X` `NEO 450-1000M-X US` `NEO 1200-1400M-X2-L` | ✓ | ✓ | ✓ | `enable_control` `export_limit` `active_power_derating_percentage` `active_power_percentage` | ✓ | ✓ | 仅限光伏功率控制 |

**不支持的设置项**：`time_slot_charge_discharge`、`duration_and_power_charge_discharge`、`remote_charge_discharge_power`。

### 3.2 储能一体机

| 清单编号 | 系列 | 型号 | OpenAPI 支持状态 | OAuth2 接入 | 设备信息 / 数据 | 下发调度 | 回读校验 | 数据推送 | 限制条件 / 备注 |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AIO-001 | MINA | `MINA 3-10KTL-HU` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 无 |
| AIO-002 | MODA | `MODA 4-15KTL3 HU` `MODA 10-15KTL3 H` `MODA 10-15KTL3 HU` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | 无 |

### 3.3 支持 VPP 调度的采集器

| 采集器型号 | VPP 调度 | 备注 |
| :--- | :---: | :--- |
| `ShineWiLan-X2` | 支持 | 无 |
| `ShineWiLan-X2 Pro` | 支持 | 无 |
| `ShineWiLanLTE` | 支持 | 无 |
| `GroHomeManager` | 支持 | 固件版本须为 `8.0.9.5` 及以上 |

---

## 4. 客户兼容性检查

针对具体部署范围：

1. 确认分配的正式服务区域与 OAuth 客户端。
2. 确认设备出现在已授权设备列表中。
3. 从 `getDeviceInfo` 记录 `model`、`communicationVersion`、`unifiedAPIver`、`deviceVersion` 与 `datalogVersion`。按第 3.3 节核对采集器型号和固件版本。
4. 将机型相关遥测字段按可选字段处理。
5. 正式调度前，在目标型号验证每个所需 `setType` 并回读设置值。
6. 遵守文档规定的按设备频率限制。

户用纯光伏逆变器的设置项支持范围见第 3.1.4 节。

## 5. 变更记录

| 日期 | 变更说明 |
| :--- | :--- |
| `2026-12-24` | 新增支持 VPP 调度的采集器清单及固件版本要求。 |
| `2026-12-24` | 新增 5 组户用纯光伏逆变器（INV-014 至 INV-018），列明支持和不支持的调度设置项。 |
| `2026-11-30` | 新增 WIT、WIS 和 MAX 三组工商业储能逆变器，并更新 WIT/WIS 排除范围。 |
| `2026-07-27` | 1) 扩充 MODA 系列机型；2) 补充 VPP 集成排除范围 |
| `2026-07-23` | 添加 VPP 集成排除范围说明：明确 SPA/WIT/WIS 系列及纯光伏逆变器不支持 VPP 调度 |
| `2026-07-23` | 删除全部 SPA、WIT、WIS 机型；更新系列名称及 INV 编号；型号分组数从 15 更新为 10 |
| `2026-07-22` | 发布仅包含逆变器的支持清单，使用紧凑状态图标、SPA/SPH 字段限制提示，并将型号逐行展示 |
| `2026-07-20` | 根据 DTC 机型库更新逆变器 / PCE 条目 |

## 相关文档

- [设备授权 API](./04_api_device_auth.md)
- [设备信息查询 API](./07_api_device_info.md)
- [设备数据查询 API](./08_api_device_data.md)
- [设备调度 API](./05_api_device_dispatch.md)
- [全局参数](./10_global_params.md)
- [附录 E 接口限流说明](./16_api_rate_limiting.md)
