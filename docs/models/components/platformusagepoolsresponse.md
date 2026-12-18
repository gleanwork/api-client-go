# PlatformUsagePoolsResponse

Response envelope for pooled budget settings operations.


## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `UsagePools`                                                                                   | [components.PlatformUsagePoolsResource](../../models/components/platformusagepoolsresource.md) | :heavy_check_mark:                                                                             | Pooled budget settings, capacity, and default alert thresholds.                                |
| `RequestID`                                                                                    | `string`                                                                                       | :heavy_check_mark:                                                                             | Server-assigned request identifier.                                                            |