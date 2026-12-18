# PlatformUsagePoolMode

Pooled-budget mode of a configured IdP billing group. VISIBILITY_ONLY lists the group without enforcing a pooled limit or consuming a 100-pool cap slot. STANDARD and DEDICATED count toward the workspace 100-pool cap.


## Example Usage

```go
import (
	"github.com/gleanwork/api-client-go/models/components"
)

value := components.PlatformUsagePoolModeVisibilityOnly

// Open enum: custom values can be created with a direct type cast
custom := components.PlatformUsagePoolMode("custom_value")
```


## Values

| Name                                  | Value                                 |
| ------------------------------------- | ------------------------------------- |
| `PlatformUsagePoolModeVisibilityOnly` | VISIBILITY_ONLY                       |
| `PlatformUsagePoolModeStandard`       | STANDARD                              |
| `PlatformUsagePoolModeDedicated`      | DEDICATED                             |