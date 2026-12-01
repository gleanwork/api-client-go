# Anonymousauthtokens

## Overview

### Available Operations

* [Create](#create) - Create an anonymous auth token

## Create

Creates a short-lived auth token for anonymous external search, for example with the [Web SDK](https://developers.glean.com/web). Call this from your backend with an API token that has anonymous permissions and the anonymous_auth_tokens:write scope, then pass the returned token to the browser. The returned token acts as no user and expires at expires_at. Any other caller gets 403, and so does a deployment where anonymous external search is off.


### Example Usage

<!-- UsageSnippet language="go" operationID="platform-anonymous-auth-tokens-create" method="post" path="/api/anonymous-auth-tokens" -->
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

    res, err := s.Anonymousauthtokens.Create(ctx)
    if err != nil {
        log.Fatal(err)
    }
    if res.PlatformCreateAnonymousAuthTokenResponse != nil {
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

**[*operations.PlatformAnonymousAuthTokensCreateResponse](../../models/operations/platformanonymousauthtokenscreateresponse.md), error**

### Errors

| Error Type                           | Status Code                          | Content Type                         |
| ------------------------------------ | ------------------------------------ | ------------------------------------ |
| apierrors.PlatformProblemDetailError | 400, 401, 403, 404, 408, 429         | application/problem+json             |
| apierrors.PlatformProblemDetailError | 500, 503                             | application/problem+json             |
| apierrors.APIError                   | 4XX, 5XX                             | \*/\*                                |