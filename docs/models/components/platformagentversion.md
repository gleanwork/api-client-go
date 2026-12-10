# PlatformAgentVersion

A named, immutable snapshot of an agent.


## Fields

| Field                                                                                                 | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `VersionID`                                                                                           | `string`                                                                                              | :heavy_check_mark:                                                                                    | Opaque ID of the version, unique within the agent. It is not an ordinal; do not sort or compare IDs.<br/> |
| `DisplayName`                                                                                         | `string`                                                                                              | :heavy_check_mark:                                                                                    | Name given to the version when it was created.                                                        |
| `CreatedAt`                                                                                           | [time.Time](https://pkg.go.dev/time#Time)                                                             | :heavy_check_mark:                                                                                    | Time the version was created.                                                                         |