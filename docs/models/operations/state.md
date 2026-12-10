# State

Which version of the agent to return, case-insensitive. `DRAFT` returns the working draft if it exists and the caller can edit it, and otherwise the published version. Editors get a never-published agent's draft with either value. Has no effect when the response includes only the agent summary.


## Example Usage

```go
import (
	"github.com/gleanwork/api-client-go/models/operations"
)

value := operations.StatePublished
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `StatePublished` | PUBLISHED        |
| `StateDraft`     | DRAFT            |