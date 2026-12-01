# Device Information Query API

## Brief Description

- Get information for devices already authorized to the current token.
- The API returns only device results that the current token is allowed to access; unauthorized devices return `DEVICE_SN_DOES_NOT_HAVE_PERMISSION`.
- Rate limit: one request per device every 60 seconds under the same `clientId`.

## Request URL

- `/oauth2/getDeviceInfo`

## Request Method

- `POST`
- `Content-Type: application/json`
- `Authorization: Bearer <token>`

## Device Info Query Flow (Concept)

```mermaid
flowchart TD
    A["User selects device"] --> B["Attach bearer access token"]
    B --> C["Call getDeviceInfo API"]
    C --> D{"Response code"}
    D -->|"0"| E["Render model battery and datalog fields"]
    D -->|"2"| F["Refresh token and retry"]
    D -->|"12"| G["Check device authorization list"]
    E --> H["Use info for monitoring and dispatch eligibility"]
```

## Device Info Query Flow (Sequence)

```mermaid
sequenceDiagram
    participant User as EndUser
    participant Service as ServiceAPI
    participant API as OAuthAPI

    User->>Service: Select target device
    Service->>API: POST getDeviceInfo
    API-->>Service: Return code and device info
    alt Code 0
        Service-->>User: Show device info
    else Code 2
        Service-->>Service: Refresh and retry
    else Code 12
        Service-->>User: Request authorization update
    end
```

## HTTP Header Parameters

| Parameter | Required | Type | Description | Example |
| :--- | :--- | :--- | :--- | :--- |
| `Authorization` | Yes | string | Access-token header | `Bearer ACCESS_TOKEN` |

## HTTP Body Parameters

| Parameter | Required | Type | Description | Example |
| :--- | :--- | :--- | :--- | :--- |
| `deviceSn` | Yes | string | Unique device serial number (SN) | `"DEVICE_SN_1"` |

## Response Parameters

| Parameter | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `code` | int | `0` means success; any other value means failure | `0` |
| `data` | object | Response payload | `{...}` |
| `message` | string | Response description | `"SUCCESSFUL_OPERATION"` |

## Request Example

```json
{
    "deviceSn": "DEVICE_SN_1"
}
```

## Response Example

```json
{
    "code": 0,
    "data": {
        "deviceSn": "DEVICE_SN_1",
        "deviceTypeName": "min",
        "model": "BDCBAT",
        "nominalPower": 6000,
        "datalogSn": "DATALOG_SN_1",
        "datalogDeviceTypeName": "ShineWiFi-X",
        "dtc": 5100,
        "communicationVersion": "ZABA-0021",
        "unifiedAPIver": null,
        "deviceVersion": null,
        "datalogVersion": "7.6.1.9",
        "existBattery": true,
        "batterySn": "BATTERY_SN_1",
        "batteryModel": "ARK 5.12-25.6XH-A1",
        "batteryCapacity": 5000,
        "batteryNominalPower": 2500,
        "authFlag": true,
        "siteName": "SITE_NAME_1",
        "latitude": "22.500753663248",
        "longitude": "113.89838917200",
        "timezone": "8.0",
        "siteAddress": "18 Lawrence Cl, MacGregor ACT 2615 Australia",
        "installationDate": "2026-08-31",
        "systemId": "afcfc8f7f79e9f8137d2f8129aefd5e3",
        "dischargeCutOffSOC": 20,
        "backupCutOffSOC": 10,
        "coupleType": "DC_COUPLE",
        "batteryList": [
            {
                "batterySn": "BATTERY_SN_1",
                "batteryModel": "ARK 5.12-25.6XH-A1",
                "batteryCapacity": 5000,
                "batteryNominalPower": 2500
            }
        ]
    },
    "message": "SUCCESSFUL_OPERATION"
}
```

```json
{
    "code": 2,
    "message": "TOKEN_IS_INVALID"
}
```

## `data` Field Definitions

| Parameter | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `deviceSn` | string | Device serial number | `"DEVICE_SN_1"` |
| `deviceTypeName` | string | Device type name | `"min"` |
| `model` | string | Device model | `"BDCBAT"` |
| `nominalPower` | int | Rated inverter power in W | `6000` |
| `datalogSn` | string | Datalogger serial number | `"DATALOG_SN_1"` |
| `datalogDeviceTypeName` | string | Datalogger type name | `"ShineWiFi-X"` |
| `dtc` | int | Numeric device-type code | `5100` |
| `communicationVersion` | string | Firmware communication version | `"ZABA-0021"` |
| `unifiedAPIver` | string \| null | Unified API version when reported; `null` when unavailable | `null` |
| `deviceVersion` | string \| null | Device firmware version when reported; `null` when unavailable | `null` |
| `datalogVersion` | string \| null | Datalogger firmware version when reported; `null` when unavailable | `"7.6.1.9"` |
| `existBattery` | boolean | Whether the device has a battery | `true` |
| `batterySn` | string | Battery serial number | `"BATTERY_SN_1"` |
| `batteryModel` | string | Battery model | `"ARK 5.12-25.6XH-A1"` |
| `batteryCapacity` | int | Battery rated capacity in Wh | `5000` |
| `batteryNominalPower` | int | Battery rated power in W | `2500` |
| `authFlag` | boolean | Whether the device is already authorized | `true` |
| `systemId` | string | Globally unique site (plant) identifier generated by the Growatt cloud; identical across all devices under the same site and stable for the site's lifetime | `"afcfc8f7f79e9f8137d2f8129aefd5e3"` |
| `siteName` | string | Name of the site (plant) the device belongs to | `"SITE_NAME_1"` |
| `latitude` | string | Site latitude in decimal degrees | `"22.500753663248"` |
| `longitude` | string | Site longitude in decimal degrees | `"113.89838917200"` |
| `timezone` | string | Site UTC offset in hours | `"8.0"` |
| `siteAddress` | string | Site address | `"18 Lawrence Cl, MacGregor ACT 2615 Australia"` |
| `installationDate` | string | Installation date in `yyyy-MM-dd` format | `"2026-08-31"` |
| `dischargeCutOffSOC` | int | Battery discharge cut-off SOC in percent | `20` |
| `backupCutOffSOC` | int | Off-grid (backup) discharge cut-off SOC in percent | `10` |
| `coupleType` | string \| null | Device coupling type: `DC_COUPLE` (DC coupling), `AC_COUPLE` (AC coupling), or `null` | `"DC_COUPLE"` |
| `batteryList` | array | Battery list | `[{...}]` |
| `batteryList[].batterySn` | string | Battery serial number in the battery list | `"BATTERY_SN_1"` |
| `batteryList[].batteryModel` | string | Battery model in the battery list | `"ARK 5.12-25.6XH-A1"` |
| `batteryList[].batteryCapacity` | int | Battery rated capacity in Wh | `5000` |
| `batteryList[].batteryNominalPower` | int | Battery rated power in W | `2500` |

## Related Documentation

- [Device Authorization API](./04_api_device_auth.md)
- [Device Data Query API](./08_api_device_data.md)
- [ESS Terminology Glossary](./12_ess_terminology.md)
