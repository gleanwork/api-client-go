# PlatformAgentsSearchResponse


## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `Agents`                                                                | [][components.PlatformAgent](../../models/components/platformagent.md)  | :heavy_check_mark:                                                      | Agents on this page that match the search request.                      |
| `HasMore`                                                               | `bool`                                                                  | :heavy_check_mark:                                                      | Whether more matching agents are available after this page.             |
| `NextCursor`                                                            | `*string`                                                               | :heavy_minus_sign:                                                      | Opaque cursor for the next page; null or absent when has_more is false. |
| `RequestID`                                                             | `string`                                                                | :heavy_check_mark:                                                      | Platform-generated request ID for support correlation.                  |