# Appendix E API Rate Limiting

## Rate Limiting Modes

| Mode | Description |
|---|---|
| `CLIENT_ONLY` | When using the Client Credentials grant, list endpoints count requests by `clientId`. All requests from the same VPP aggregator share one quota for that endpoint. |
| `CLIENT_AND_DEVICE` | Requests are counted by `clientId` and `deviceSn`. Each device has a separate quota for this endpoint under the same `clientId`. |
| `CLIENT_AND_ENDUSER` | When using the Authorization Code grant, list endpoints count requests by `clientId` and end-user. Each end-user has a separate quota for that endpoint within the same VPP aggregator. |

---

## Rate Limiting Configuration by Endpoint

| Endpoint Path | Method Name | Rate Limit Window | Rate Limiting Mode |
|---|---|---|---|
| `POST /oauth2/getDeviceInfo` | `getDeviceInfo` | 10 requests/60 s | `CLIENT_AND_DEVICE` |
| `POST /oauth2/getDeviceData` | `getDeviceData` | 10s | `CLIENT_AND_DEVICE` |
| `POST /oauth2/getDeviceEnergyData` | `getDeviceEnergyData` | 60s | `CLIENT_AND_DEVICE` |
| `POST /oauth2/getDeviceDailyDetail` | `getDeviceDailyDetail` | 60s | `CLIENT_AND_DEVICE` |
| `POST /oauth2/getDeviceOperationMode` | `getDeviceOperationMode` | 60s | `CLIENT_AND_DEVICE` |
| `POST /oauth2/deviceDispatch` | `deviceDispatch` | 5s | `CLIENT_AND_DEVICE` |
| `POST /oauth2/readDeviceDispatch` | `readDeviceDispatch` | 5s | `CLIENT_AND_DEVICE` |
| `POST /oauth2/getDeviceList` | `getApiDeviceList` | 10 requests/60 s | `CLIENT_AND_ENDUSER` |
| `POST /oauth2/getDeviceListAuthed` | `getApiDeviceListAuth` | 10 requests/60 s | `CLIENT_AND_ENDUSER`；`CLIENT_ONLY` |

---

## Rate Limit Response Example

When a rate limit is exceeded, the API returns:

```json
{
  "code": 105,
  "data": null,
  "message": "Endpoint rate limited for clientId=client***, retry after 43217ms"
}
```

- `clientId` shows only the first 6 characters, with the rest masked as `***`
- `retry after Xms` indicates the remaining milliseconds until the current rate limit window ends

---

## Related Documentation

- [Device Information Query API](./07_api_device_info.md)
- [Device Data Query API](./08_api_device_data.md)
- [Device Operation Mode API](./12_api_operation_mode.md)
- [Device Dispatch API](./05_api_device_dispatch.md)
- [Read Dispatch API](./06_api_read_dispatch.md)
- [API Troubleshooting](./11_api_troubleshooting.md)
