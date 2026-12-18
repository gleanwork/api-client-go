# PlatformUsagePoolNotifyAction

Workspace-wide pooled budget notification threshold.


## Fields

| Field                                                                                                        | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `Type`                                                                                                       | [components.PlatformUsagePoolNotifyActionType](../../models/components/platformusagepoolnotifyactiontype.md) | :heavy_check_mark:                                                                                           | Notification action kind for workspace-wide pooled budget alerts.                                            |
| `AtPercent`                                                                                                  | `float32`                                                                                                    | :heavy_check_mark:                                                                                           | Integer usage percentage in (0, 100] that triggers admin alerts.                                             |