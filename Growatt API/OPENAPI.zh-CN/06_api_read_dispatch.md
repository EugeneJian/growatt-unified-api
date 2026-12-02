# 读取设备调度参数 API

## 简要描述

- 根据设备 SN 读取设备相关参数。
- 接口仅返回当前 token 有权限访问的设备读取结果；无权限设备会返回 `DEVICE_SN_DOES_NOT_HAVE_PERMISSION`。
- 下发回读请求频率上限：`1 request / 5 sec / device`（`12 RPM`）。同一 `clientId` 下，每台设备独立计数。

## 请求 URL

- `/oauth2/readDeviceDispatch`

## 请求方式

- `POST`
- `Content-Type: application/json`
- `Authorization: Bearer <token>`

## 回读校验流程（概念）

```mermaid
flowchart TD
    A["需要当前参数值"] --> B["使用 deviceSn setType requestId 构造请求"]
    B --> C["调用 readDeviceDispatch 接口"]
    C --> D{"响应 code"}
    D -->|"0"| E["解析 data 数组 / 对象 / 数值"]
    D -->|"5 或 16"| F["延迟后重试"]
    D -->|"7 或其他"| G["停止并检查权限或设备类型"]
    E --> H["与预期下发计划进行比对"]
    H --> I["继续控制闭环"]
    F --> C
```

## 回读校验流程（时序）

```mermaid
sequenceDiagram
    participant Scheduler as DispatchScheduler
    participant API as OAuthAPI
    participant Verifier as DispatchVerifier

    Scheduler->>API: POST readDeviceDispatch
    API-->>Scheduler: 返回 code 和 data
    alt Code 0
        Scheduler->>Verifier: 与预期值比对
        Verifier-->>Scheduler: 返回校验结果
    else Code 5 或 16
        Scheduler-->>Scheduler: 等待后重试
        Scheduler->>API: 重试 readDeviceDispatch
    else Code 7 或其他
        Scheduler-->>Scheduler: 停止并排查原因
    end
```

## 请求参数说明

| 参数名 | 类型 | 是否必选 | 说明 |
| :--- | :--- | :--- | :--- |
| `deviceSn` | string | 是 | 设备 SN |
| `setType` | string | 是 | 设置的参数枚举，例如 `export_limit` |
| `requestId` | string | 是 | 表示本次调用唯一标识 |

## 请求示例

```json
{
    "deviceSn": "DEVICE_SN_1",
    "setType": "export_limit",
    "requestId": "20260402093000123abcdef123456789"
}
```

## 返回参数说明

| 参数名 | 类型 | 说明 |
| :--- | :--- | :--- |
| `code` | int | 接口返回状态码，`0` 成功，其余失败 |
| `data` | array \| object \| number \| null | 结果值；成功时的结构随 `setType` 变化 |
| `message` | string | 返回说明 |

## 返回示例

### 读取成功：数组型

```json
{
    "code": 0,
    "data": [
        {
            "startTime": "16:00",
            "endTime": "18:00",
            "percentage": 80
        },
        {
            "startTime": "19:00",
            "endTime": "21:00",
            "percentage": -80
        }
    ],
    "message": "success"
}
```

### 读取成功：对象型

```json
{
    "code": 0,
    "data": {
        "exportLimitEnabled": 1,
        "percentage": 20
    },
    "message": "success"
}
```

### 读取成功：数值型

```json
{
    "code": 0,
    "data": 1,
    "message": "SUCCESSFUL_OPERATION"
}
```

### 设备离线

```json
{
    "code": 5,
    "data": null,
    "message": "DEVICE_OFFLINE"
}
```

### 读取参数失败

```json
{
    "code": 18,
    "data": null,
    "message": "READ_DEVICE_PARAM_FAIL"
}
```

### 请求次数限制

```json
{
    "code": 105,
    "data": null,
    "message": "Endpoint rate limited for clientId=client***, retry after 43217ms"
}
```

## 客户端实现建议

- 始终携带必填的 `requestId`，并为每个请求生成唯一值。
- 根据 `setType` 解析 `data`；成功时可能为数组、对象或数值。
- 轮询回读结果时遵守文档规定的按设备限流要求。

## 各 `setType` 的成功返回结构

- 数组：`time_slot_charge_discharge`
- 对象：`duration_and_power_charge_discharge`、`export_limit`
- 数值：`enable_control`、`active_power_derating_percentage`、`active_power_percentage`、`remote_charge_discharge_power`

## 相关文档

- [设备调度 API](./05_api_device_dispatch.md)
- [全局参数说明](./10_global_params.md)
- [储能术语表](./12_ess_terminology.md)
