# Device Authorization API

This page documents `getDeviceList`, `bindDevice`, `getDeviceListAuthed`, and `unbindDevice`.

## Authorization Sequence

```mermaid
sequenceDiagram
    participant User as EndUser
    participant Client as PlatformApp
    participant API as OAuthAPI

    Client->>API: POST getDeviceList
    API-->>Client: Return candidate list
    Client-->>User: Show candidates
    User->>Client: Select devices
    Client->>API: POST bindDevice
    API-->>Client: Return bind status
    Client->>API: POST getDeviceListAuthed
    API-->>Client: Return authorized list
    opt Optional revoke
        Client->>API: POST unbindDevice
        API-->>Client: Return unbind status
    end
```

## 1 Get Candidate Devices

### Brief Description

- Get the device list that can be authorized to the third-party platform.
- Prerequisite: the end user has already registered a Growatt account and added devices under that account.
- Supported only in `authorization_code` mode.

### Request URL

- `/oauth2/getDeviceList`
- Rate limit: one request per end-user every 60 seconds under the same `clientId` (`CLIENT_AND_ENDUSER`).

### Request Method

- `POST`
- `Authorization: Bearer <token>`

### Request Example

```json
// No request body
```

### Response Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `code` | int | `0` means success; any other value means failure |
| `data` | array | Candidate-device records; returned on success |
| `message` | string | Response description |

### Response Example

```json
{
    "code": 0,
    "data": [
        {
            "deviceSn": "DEVICE_SN_1",
            "deviceTypeName": "sph-s",
            "model": "SPH 10000TL-HU (AU)",
            "nominalPower": 15000,
            "datalogSn": "DATALOG_SN_1",
            "dtc": 21300,
            "communicationVersion": "ZCEA-0005",
            "authFlag": true
        },
        {
            "deviceSn": "DEVICE_SN_2",
            "deviceTypeName": "min",
            "model": "MIN 5000TL-XH2",
            "nominalPower": 6000,
            "datalogSn": "DATALOG_SN_2",
            "dtc": 5100,
            "communicationVersion": "ZABA-0023",
            "authFlag": false
        }
    ],
    "message": "SUCCESSFUL_OPERATION"
}
```

```json
{
    "code": 2,
    "message": "TOKEN_IS_INVALID"
}
```

```json
{
    "code": 103,
    "message": "WRONG_GRANT_TYPE"
}
```

### `data` Fields

| Parameter | Description |
| :--- | :--- |
| `deviceSn` | Device serial number |
| `deviceTypeName` | Device type name |
| `model` | Device model |
| `nominalPower` | Rated inverter power in W |
| `datalogSn` | Datalogger serial number |
| `dtc` | Numeric device-type code |
| `communicationVersion` | Firmware communication version |
| `authFlag` | Whether the device is already authorized |

## 2 Bind Devices

### Brief Description

- Authorize end-user devices to the third-party platform.

### Request URL

- `/oauth2/bindDevice`

### Request Method

- `POST`
- `Content-Type: application/json`
- `Authorization: Bearer <token>`

### Request Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `deviceSnList` | array | Yes | Non-empty list of device serial entries |
| `deviceSnList[].deviceSn` | string | Yes | Device serial number |
| `deviceSnList[].pinCode` | string | Required in client-credentials mode | Device PIN code |

### Request Examples

#### Authorization-Code Mode

```json
{
    "deviceSnList": [
        {
            "deviceSn": "DEVICE_SN_1"
        },
        {
            "deviceSn": "DEVICE_SN_2"
        }
    ]
}
```

#### Client Mode

```json
{
    "deviceSnList": [
        {
            "deviceSn": "DEVICE_SN_1",
            "pinCode": "PIN001"
        },
        {
            "deviceSn": "DEVICE_SN_2",
            "pinCode": "PIN002"
        }
    ]
}
```

### Response Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `code` | int | `0` means success; any other value means failure |
| `data` | array \| number \| null | Result detail. Use `code` to determine success; unauthorized device SNs may be returned as an array |
| `message` | string | Response description |

### Response Examples

```json
{
    "code": 0,
    "data": null,
    "message": "SUCCESSFUL_OPERATION"
}
```

```json
{
    "code": 2,
    "message": "TOKEN_IS_INVALID"
}
```

```json
{
    "code": 19,
    "message": "DEVICE_ID_ALREADY_EXISTS"
}
```

```json
{
    "code": 12,
    "data": [
        "DEVICE_SN_2"
    ],
    "message": "DEVICE_SN_DOES_NOT_HAVE_PERMISSION"
}
```

### Response Handling

- Treat `code=0` as a successful bind operation.
- Do not require a single fixed `data` shape for success responses.
- For permission failures, use the device SN values in `data` to identify devices that were not bound.
- Use `deviceSn`, not `datalogSn`, in device-level API requests.

## 3 Get Authorized Devices

### Brief Description

- Get the devices that are already authorized under the current token.

### Request URL

- `/oauth2/getDeviceListAuthed`
- Rate limit: one request per 60 seconds. With Authorization Code, each end-user has a separate quota under the same `clientId`. With Client Credentials, all calls under the same `clientId` share one quota.

### Request Method

- `POST`
- `Authorization: Bearer <token>`

### Request Example

```json
// No request body
```

### Response Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `code` | int | `0` means success; any other value means failure |
| `data` | array | Authorized-device records; returned on success |
| `message` | string | Response description |

### Response Example

```json
{
    "code": 0,
    "data": [
        {
            "deviceSn": "DEVICE_SN_1",
            "deviceTypeName": "sph-s",
            "model": "SPH 10000TL-HU (AU)",
            "nominalPower": 15000,
            "datalogSn": "DATALOG_SN_1",
            "dtc": 21300,
            "communicationVersion": "ZCEA-0005",
            "authFlag": true
        }
    ],
    "message": "SUCCESSFUL_OPERATION"
}
```

```json
{
    "code": 2,
    "message": "TOKEN_IS_INVALID"
}
```

## 4 Unbind Devices

### Brief Description

- Remove device authorization from the third-party platform.

### Request URL

- `/oauth2/unbindDevice`

### Request Method

- `POST`
- `Content-Type: application/json`
- `Authorization: Bearer <token>`

### Request Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `deviceSnList` | array | Yes | List of device serial numbers to unbind |

### Request Example

```json
{
    "deviceSnList": [
        "DEVICE_SN_1",
        "DEVICE_SN_2"
    ]
}
```

### Response Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `code` | int | `0` means success; any other value means failure |
| `data` | null | No response payload on success |
| `message` | string | Response description |

### Response Examples

```json
{
    "code": 0,
    "data": null,
    "message": "SUCCESSFUL_OPERATION"
}
```

```json
{
    "code": 2,
    "message": "TOKEN_IS_INVALID"
}
```

## Related Documentation

- [Authentication Guide](./01_authentication.md)
- [Troubleshooting FAQ](./11_api_troubleshooting.md)
- [ESS Terminology Glossary](./12_ess_terminology.md)
