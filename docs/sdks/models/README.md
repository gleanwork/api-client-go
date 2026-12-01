# Models

## Overview

### Available Operations

* [List](#list) - List models

## List

Lists the models that the deployment configures for the caller. `endpoints` reports which Platform endpoints accept each model. For a caller that passes the access check, a model without `endpoints.chat` is rejected at `/model`. Other request checks still apply.


### Example Usage

<!-- UsageSnippet language="go" operationID="platform-models-list" method="get" path="/api/models" -->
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

    res, err := s.Models.List(ctx, apiclientgo.Pointer[int64](20), nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.PlatformModelsListResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                  | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `ctx`                                                                      | [context.Context](https://pkg.go.dev/context#Context)                      | :heavy_check_mark:                                                         | The context to use for the request.                                        |
| `pageSize`                                                                 | `*int64`                                                                   | :heavy_minus_sign:                                                         | Maximum number of models to return. Defaults to 20. Maximum is 100.        |
| `cursor`                                                                   | `*string`                                                                  | :heavy_minus_sign:                                                         | Opaque pagination cursor from a previous response. Cursors do not expire.<br/> |
| `opts`                                                                     | [][operations.Option](../../models/operations/option.md)                   | :heavy_minus_sign:                                                         | The options for this request.                                              |

### Response

**[*operations.PlatformModelsListResponse](../../models/operations/platformmodelslistresponse.md), error**

### Errors

| Error Type                           | Status Code                          | Content Type                         |
| ------------------------------------ | ------------------------------------ | ------------------------------------ |
| apierrors.PlatformProblemDetailError | 400, 401, 403, 404, 408, 429         | application/problem+json             |
| apierrors.PlatformProblemDetailError | 500, 503                             | application/problem+json             |
| apierrors.APIError                   | 4XX, 5XX                             | \*/\*                                |