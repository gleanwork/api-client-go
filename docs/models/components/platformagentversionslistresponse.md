# PlatformAgentVersionsListResponse

One page of saved versions of an agent.


## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `Results`                                                                            | [][components.PlatformAgentVersion](../../models/components/platformagentversion.md) | :heavy_check_mark:                                                                   | Versions of the agent, newest first.                                                 |
| `HasMore`                                                                            | `bool`                                                                               | :heavy_check_mark:                                                                   | Whether more versions are available after this page.                                 |
| `NextCursor`                                                                         | `*string`                                                                            | :heavy_minus_sign:                                                                   | Opaque cursor for the next page; null or absent when has_more is false.              |
| `RequestID`                                                                          | `string`                                                                             | :heavy_check_mark:                                                                   | Platform-generated request ID for support correlation.                               |