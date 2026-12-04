# PlatformAgentRunTrigger

What started an agent run. MANUAL is a user or API request, SCHEDULE is a recurring schedule, CONTENT_CHANGE is a change to indexed content, and CONTENT_SCHEDULE is a time relative to a content event such as a meeting.


## Example Usage

```go
import (
	"github.com/gleanwork/api-client-go/models/components"
)

value := components.PlatformAgentRunTriggerManual

// Open enum: custom values can be created with a direct type cast
custom := components.PlatformAgentRunTrigger("custom_value")
```


## Values

| Name                                     | Value                                    |
| ---------------------------------------- | ---------------------------------------- |
| `PlatformAgentRunTriggerManual`          | MANUAL                                   |
| `PlatformAgentRunTriggerSchedule`        | SCHEDULE                                 |
| `PlatformAgentRunTriggerContentChange`   | CONTENT_CHANGE                           |
| `PlatformAgentRunTriggerContentSchedule` | CONTENT_SCHEDULE                         |