# PlatformReasoningEffort

How much reasoning a model applies to a turn, from least effort to most.


## Example Usage

```go
import (
	"github.com/gleanwork/api-client-go/models/components"
)

value := components.PlatformReasoningEffortNone

// Open enum: custom values can be created with a direct type cast
custom := components.PlatformReasoningEffort("custom_value")
```


## Values

| Name                             | Value                            |
| -------------------------------- | -------------------------------- |
| `PlatformReasoningEffortNone`    | NONE                             |
| `PlatformReasoningEffortMinimal` | MINIMAL                          |
| `PlatformReasoningEffortLow`     | LOW                              |
| `PlatformReasoningEffortMedium`  | MEDIUM                           |
| `PlatformReasoningEffortHigh`    | HIGH                             |
| `PlatformReasoningEffortXhigh`   | XHIGH                            |
| `PlatformReasoningEffortMax`     | MAX                              |