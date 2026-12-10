# PlatformAgentExecutionStatus

Status of the agent run. `requires_input` means the run paused for user input; continue it by creating a run with `USER` messages and this run's `metadata.chat_session_id`. Tool approval pauses require DURABLE execution.


## Example Usage

```go
import (
	"github.com/gleanwork/api-client-go/models/components"
)

value := components.PlatformAgentExecutionStatusError

// Open enum: custom values can be created with a direct type cast
custom := components.PlatformAgentExecutionStatus("custom_value")
```


## Values

| Name                                        | Value                                       |
| ------------------------------------------- | ------------------------------------------- |
| `PlatformAgentExecutionStatusError`         | error                                       |
| `PlatformAgentExecutionStatusSuccess`       | success                                     |
| `PlatformAgentExecutionStatusRequiresInput` | requires_input                              |