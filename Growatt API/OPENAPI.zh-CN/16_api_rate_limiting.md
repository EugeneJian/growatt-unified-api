# 附录 E 接口限流说明

## 限流模式说明

| 模式 | 含义 |
|---|---|
| `CLIENT_ONLY` | 使用 Client Credentials 模式进行身份认证时，列表接口按 `clientId` 计数。同一 VPP 聚合商对该接口的所有请求共享一份配额。 |
| `CLIENT_AND_DEVICE` | 按 `clientId` 和 `deviceSn` 计数。同一 `clientId` 下，每台设备对该接口有独立配额。 |
| `CLIENT_AND_ENDUSER` | 使用 Authorization Code 模式进行身份认证时，列表接口按 `clientId` 和终端用户计数。同一 VPP 聚合商下，每个终端用户对该接口有独立配额。 |

---

## 各接口限流配置

| 接口路径 | 方法名 | 限流窗口 | 限流模式 |
|---|---|---|---|
| `POST /oauth2/getDeviceInfo` | `getDeviceInfo` | 10 次/60 秒 | `CLIENT_AND_DEVICE` |
| `POST /oauth2/getDeviceData` | `getDeviceData` | 10s | `CLIENT_AND_DEVICE` |
| `POST /oauth2/getDeviceEnergyData` | `getDeviceEnergyData` | 60s | `CLIENT_AND_DEVICE` |
| `POST /oauth2/getDeviceDailyDetail` | `getDeviceDailyDetail` | 60s | `CLIENT_AND_DEVICE` |
| `POST /oauth2/getDeviceOperationMode` | `getDeviceOperationMode` | 60s | `CLIENT_AND_DEVICE` |
| `POST /oauth2/deviceDispatch` | `deviceDispatch` | 5s | `CLIENT_AND_DEVICE` |
| `POST /oauth2/readDeviceDispatch` | `readDeviceDispatch` | 5s | `CLIENT_AND_DEVICE` |
| `POST /oauth2/getDeviceList` | `getApiDeviceList` | 10 次/60 秒 | `CLIENT_AND_ENDUSER` |
| `POST /oauth2/getDeviceListAuthed` | `getApiDeviceListAuth` | 10 次/60 秒 | `CLIENT_AND_ENDUSER`；`CLIENT_ONLY` |

---

## 触发限流后的响应示例

当触发接口限流时，API 返回：

```json
{
  "code": 105,
  "data": null,
  "message": "Endpoint rate limited for clientId=client***, retry after 43217ms"
}
```

- `clientId` 只展示前 6 位，其余用 `***` 脱敏
- `retry after Xms` 为距本次限流窗口结束的剩余毫秒数

---

## 相关文档

- [设备信息查询 API](./07_api_device_info.md)
- [设备数据查询 API](./08_api_device_data.md)
- [设备运行模式查询 API](./12_api_operation_mode.md)
- [设备调度 API](./05_api_device_dispatch.md)
- [读取调度 API](./06_api_read_dispatch.md)
- [API 故障排查](./11_api_troubleshooting.md)
