# Growatt Open API Release Notes

## 2026-12-24

| Update | Affected APIs | Type |
|---|---|---|
| Updated each limit to 10 requests per 60 seconds. | `getDeviceInfo`, `getDeviceList`, `getDeviceListAuthed` | Rate limits |
| Added five residential PV-only groups and documented dispatch support for commercial and industrial storage inverters. | `deviceDispatch` | Inverters |
| Listed four dataloggers. GroHomeManager requires firmware 8.0.9.5 or later. | `deviceDispatch` | Dataloggers |

---

## 2026-12-02

| Update | Affected APIs | Type |
|---|---|---|
| Added WIT, WIS and MAX commercial and industrial storage inverter groups. | / | New models |
| Updated troubleshooting for 10 device fault codes. | / | Troubleshooting |
| Clarified rate limits and retry guidance for code `105`. | / | Rate limits |

---

## 2026-10-26

### Device Dispatch

| Update | Affected APIs | Type |
|--------|---------------|------|
| Added the `fillOnly` enum value to `value.type` for `setType=duration_and_power_charge_discharge`.<br />In `fillOnly` mode, the battery can charge from surplus PV, but does not power loads or export energy to the grid. | `deviceDispatch` | new enum value |

---

## 2026-10-19

### Device Information

| Update | Affected APIs | Type |
|--------|---------------|------|
| Added the `coupleType` response field: `DC_COUPLE`, `AC_COUPLE`, or `null` | `getDeviceInfo` | new field |

---

## 2026-09-24

### Global Parameters

| Update | Affected APIs | Type |
|--------|--------------|------|
| Added the current Growatt response error codes | / | documentation |

### Historical Data

| Update | Affected APIs | Type |
|--------|--------------|------|
| Updated response structure examples for `getDeviceEnergyData` and `getDeviceDailyDetail` | `getDeviceEnergyData`, `getDeviceDailyDetail` | documentation |

---

## 2026-09-11

### Historical Data

| Update | Affected APIs | Type |
|--------|--------------|------|
| Added historical data query API supporting monthly daily energy statistics and intraday sampling detail | `HistoricalData` | new API |

### Device Information

| Update | Affected APIs | Type |
|--------|---------------|------|
| Added `siteAddress` and `installationDate` fields | `getDeviceInfo` | new fields |

### Device Data

| Update | Affected APIs | Type |
|--------|---------------|------|
| SPH models now support `maxChargePower` and `maxDischargePower` fields | `getDeviceData`, push messages | field support expansion |

---

## 2026-09-09

### Global Parameters

| Update | Affected APIs | Type |
|--------|--------------|------|
| Added detailed descriptions for `type` field modes in `duration_and_power_charge_discharge` parameter (see 10_global_params) | / | documentation |

---

## 2026-08-14

### Device Information

| Update | Affected APIs | Type |
|--------|---------------|------|
| Added `systemId` field for site identification | `getDeviceInfo` | enhancement |

### Device Dispatch

| Update | Affected APIs | Type |
|--------|---------------|------|
| Documented `duration_and_power_charge_discharge` parameter field specifications | `deviceDispatch` | documentation |

---

## 2026-07-27

### Device Data

| Update | Affected APIs | Type |
|--------|---------------|------|
| Removed `smartLoadPower` field | `getDeviceData` | fix |

### Product Support

| Update | Affected APIs | Type |
|--------|---------------|------|
| Updated supported inverter/PCE model list | / | documentation |

### Rate Limiting

| Update | Affected APIs | Type |
|--------|---------------|------|
| Published API rate-limiting rules | All APIs | documentation |

---

## 2026-07-17

### Device Information

| Update | Affected APIs | Type |
|--------|---------------|------|
| Added site metadata fields: `siteName`, `latitude`, `longitude`, `timezone`, `dischargeCutOffSOC`, `backupCutOffSOC` | `getDeviceInfo` | enhancement |

### Device Data

| Update | Affected APIs | Type |
|--------|---------------|------|
| Added `maxChargePower`, `maxDischargePower`, `epvToday` fields | `getDeviceData` | enhancement |

---

## 2026-04-24

### Documentation

| Update | Affected APIs | Type |
|--------|---------------|------|
| Initial public release of Growatt Open API documentation | All APIs | new |
