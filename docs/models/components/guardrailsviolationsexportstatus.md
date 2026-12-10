# GuardrailsViolationsExportStatus

Current lifecycle state of the export job.

## Example Usage

```go
import (
	"github.com/gleanwork/api-client-go/models/components"
)

value := components.GuardrailsViolationsExportStatusPending

// Open enum: custom values can be created with a direct type cast
custom := components.GuardrailsViolationsExportStatus("custom_value")
```


## Values

| Name                                         | Value                                        |
| -------------------------------------------- | -------------------------------------------- |
| `GuardrailsViolationsExportStatusPending`    | PENDING                                      |
| `GuardrailsViolationsExportStatusInProgress` | IN_PROGRESS                                  |
| `GuardrailsViolationsExportStatusCompleted`  | COMPLETED                                    |
| `GuardrailsViolationsExportStatusFailed`     | FAILED                                       |