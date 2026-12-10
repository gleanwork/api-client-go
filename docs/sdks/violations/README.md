# Client.Agents.Guardrails.Violations

## Overview

### Available Operations

* [Create](#create) - Creates guardrails violations export
* [List](#list) - Lists guardrails violations exports
* [Retrieve](#retrieve) - Gets guardrails violations export
* [Download](#download) - Downloads guardrails violations export

## Create

Creates a new guardrails violations export job. Returns immediately with status PENDING; poll GET /agents/guardrails/violations/exports/{id} until the job reaches a terminal state, then download the file.


### Example Usage

<!-- UsageSnippet language="go" operationID="createguardrailsviolationsexport" method="post" path="/rest/api/v1/agents/guardrails/violations/exports" -->
```go
package main

import(
	"context"
	"os"
	apiclientgo "github.com/gleanwork/api-client-go"
	"github.com/gleanwork/api-client-go/models/components"
	"log"
)

func main() {
    ctx := context.Background()

    s := apiclientgo.New(
        apiclientgo.WithSecurity(os.Getenv("GLEAN_API_TOKEN")),
    )

    res, err := s.Client.Agents.Guardrails.Violations.Create(ctx, components.ExportGuardrailsViolationsRequest{
        FileName: "example.file",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.GuardrailsViolationsExport != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                    | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                        | :heavy_check_mark:                                                                                           | The context to use for the request.                                                                          |
| `request`                                                                                                    | [components.ExportGuardrailsViolationsRequest](../../models/components/exportguardrailsviolationsrequest.md) | :heavy_check_mark:                                                                                           | The request object to use for the request.                                                                   |
| `opts`                                                                                                       | [][operations.Option](../../models/operations/option.md)                                                     | :heavy_minus_sign:                                                                                           | The options for this request.                                                                                |

### Response

**[*operations.CreateguardrailsviolationsexportResponse](../../models/operations/createguardrailsviolationsexportresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| apierrors.APIError | 4XX, 5XX           | \*/\*              |

## List

Lists all guardrails violations exports ordered by start time descending.

### Example Usage

<!-- UsageSnippet language="go" operationID="listguardrailsviolationsexports" method="get" path="/rest/api/v1/agents/guardrails/violations/exports" -->
```go
package main

import(
	"context"
	"os"
	apiclientgo "github.com/gleanwork/api-client-go"
	"log"
)

func main() {
    ctx := context.Background()

    s := apiclientgo.New(
        apiclientgo.WithSecurity(os.Getenv("GLEAN_API_TOKEN")),
    )

    res, err := s.Client.Agents.Guardrails.Violations.List(ctx)
    if err != nil {
        log.Fatal(err)
    }
    if res.ListGuardrailsViolationsExportsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `ctx`                                                    | [context.Context](https://pkg.go.dev/context#Context)    | :heavy_check_mark:                                       | The context to use for the request.                      |
| `opts`                                                   | [][operations.Option](../../models/operations/option.md) | :heavy_minus_sign:                                       | The options for this request.                            |

### Response

**[*operations.ListguardrailsviolationsexportsResponse](../../models/operations/listguardrailsviolationsexportsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| apierrors.APIError | 4XX, 5XX           | \*/\*              |

## Retrieve

Gets export metadata and polls the job status.

### Example Usage

<!-- UsageSnippet language="go" operationID="getguardrailsviolationsexport" method="get" path="/rest/api/v1/agents/guardrails/violations/exports/{id}" -->
```go
package main

import(
	"context"
	"os"
	apiclientgo "github.com/gleanwork/api-client-go"
	"log"
)

func main() {
    ctx := context.Background()

    s := apiclientgo.New(
        apiclientgo.WithSecurity(os.Getenv("GLEAN_API_TOKEN")),
    )

    res, err := s.Client.Agents.Guardrails.Violations.Retrieve(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.GuardrailsViolationsExport != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `ctx`                                                    | [context.Context](https://pkg.go.dev/context#Context)    | :heavy_check_mark:                                       | The context to use for the request.                      |
| `id`                                                     | `string`                                                 | :heavy_check_mark:                                       | The ID of the export to fetch.                           |
| `opts`                                                   | [][operations.Option](../../models/operations/option.md) | :heavy_minus_sign:                                       | The options for this request.                            |

### Response

**[*operations.GetguardrailsviolationsexportResponse](../../models/operations/getguardrailsviolationsexportresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| apierrors.APIError | 4XX, 5XX           | \*/\*              |

## Download

Downloads the completed export file as an NDJSON stream (one violation per line).

### Example Usage

<!-- UsageSnippet language="go" operationID="downloadguardrailsviolationsexport" method="get" path="/rest/api/v1/agents/guardrails/violations/exports/{id}/download" -->
```go
package main

import(
	"context"
	"os"
	apiclientgo "github.com/gleanwork/api-client-go"
	"log"
)

func main() {
    ctx := context.Background()

    s := apiclientgo.New(
        apiclientgo.WithSecurity(os.Getenv("GLEAN_API_TOKEN")),
    )

    res, err := s.Client.Agents.Guardrails.Violations.Download(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.Res != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `ctx`                                                    | [context.Context](https://pkg.go.dev/context#Context)    | :heavy_check_mark:                                       | The context to use for the request.                      |
| `id`                                                     | `string`                                                 | :heavy_check_mark:                                       | The ID of the export to download.                        |
| `opts`                                                   | [][operations.Option](../../models/operations/option.md) | :heavy_minus_sign:                                       | The options for this request.                            |

### Response

**[*operations.DownloadguardrailsviolationsexportResponse](../../models/operations/downloadguardrailsviolationsexportresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| apierrors.APIError | 4XX, 5XX           | \*/\*              |