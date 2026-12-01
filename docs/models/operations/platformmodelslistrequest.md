# PlatformModelsListRequest


## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `PageSize`                                                                 | `*int64`                                                                   | :heavy_minus_sign:                                                         | Maximum number of models to return. Defaults to 20. Maximum is 100.        |
| `Cursor`                                                                   | `*string`                                                                  | :heavy_minus_sign:                                                         | Opaque pagination cursor from a previous response. Cursors do not expire.<br/> |