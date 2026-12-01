# PlatformModelsListResponse

A paginated list of models configured for the caller.


## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `Results`                                                              | [][components.PlatformModel](../../models/components/platformmodel.md) | :heavy_check_mark:                                                     | Models configured for the caller, ordered by `id`.                     |
| `HasMore`                                                              | `bool`                                                                 | :heavy_check_mark:                                                     | Whether additional results are available.                              |
| `NextCursor`                                                           | `*string`                                                              | :heavy_check_mark:                                                     | Cursor for the next page, or null when no more results are available.  |
| `RequestID`                                                            | `string`                                                               | :heavy_check_mark:                                                     | Platform-generated request ID for support correlation.                 |