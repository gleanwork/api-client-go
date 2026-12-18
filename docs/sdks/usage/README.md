# Admin.Usage

## Overview

### Available Operations

* [GetPools](#getpools) - Get pooled budget settings and capacity
* [UpdatePools](#updatepools) - Update pooled budget modes, dedicated rankings, and default alerts

## GetPools

Retrieve pooled-budget configuration, 100-pool cap usage, configured IdP group modes and dedicated priority rankings, pooled departments, and workspace-wide POOLED_BUDGET_DEFAULT alert thresholds. Requires admin.usage.limits:read and permission to read workspace billing; pooled budgets must be enabled for the workspace.


### Example Usage

<!-- UsageSnippet language="go" operationID="platform-admin-usage-pools-get" method="get" path="/api/admin/usage/pools" -->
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

    res, err := s.Admin.Usage.GetPools(ctx)
    if err != nil {
        log.Fatal(err)
    }
    if res.PlatformUsagePoolsResponse != nil {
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

**[*operations.PlatformAdminUsagePoolsGetResponse](../../models/operations/platformadminusagepoolsgetresponse.md), error**

### Errors

| Error Type                           | Status Code                          | Content Type                         |
| ------------------------------------ | ------------------------------------ | ------------------------------------ |
| apierrors.PlatformProblemDetailError | 400, 401, 403, 404, 408, 429         | application/problem+json             |
| apierrors.PlatformProblemDetailError | 500, 503                             | application/problem+json             |
| apierrors.APIError                   | 4XX, 5XX                             | \*/\*                                |

## UpdatePools

Update pooled IdP group modes (VISIBILITY_ONLY, STANDARD, or DEDICATED), dedicated pool priority ordering, and workspace-wide POOLED_BUDGET_DEFAULT notification thresholds. When both idp_group_updates and dedicated_rankings are supplied, mode updates are applied before priority ranking updates. Adding STANDARD or DEDICATED IdP groups beyond the 100-pool cap returns 409 Conflict. Requires admin.usage.limits:write and permission to edit workspace billing; pooled budgets must be enabled for the workspace.


### Example Usage

<!-- UsageSnippet language="go" operationID="platform-admin-usage-pools-update" method="patch" path="/api/admin/usage/pools" -->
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

    res, err := s.Admin.Usage.UpdatePools(ctx, components.CreatePlatformUpdateUsagePoolsRequestUnionPlatformUpdateUsagePoolsRequest1(
        components.PlatformUpdateUsagePoolsRequest1{
            IdpGroupUpdates: []components.PlatformUsageIdpGroupPoolUpdate{
                components.PlatformUsageIdpGroupPoolUpdate{
                    IdpGroupID: "g1.T0tUQTplbmdpbmVlcmluZw",
                    Mode: components.PlatformUsagePoolModeDedicated,
                },
            },
            DedicatedRankings: []string{
                "g1.T0tUQTplbmdpbmVlcmluZw",
            },
            PooledBudgetDefaultActions: []components.PlatformUsagePoolNotifyAction{
                components.PlatformUsagePoolNotifyAction{
                    Type: components.PlatformUsagePoolNotifyActionTypeNotify,
                    AtPercent: 80.0,
                },
            },
        },
    ))
    if err != nil {
        log.Fatal(err)
    }
    if res.PlatformUsagePoolsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                          | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                                              | :heavy_check_mark:                                                                                                 | The context to use for the request.                                                                                |
| `request`                                                                                                          | [components.PlatformUpdateUsagePoolsRequestUnion](../../models/components/platformupdateusagepoolsrequestunion.md) | :heavy_check_mark:                                                                                                 | The request object to use for the request.                                                                         |
| `opts`                                                                                                             | [][operations.Option](../../models/operations/option.md)                                                           | :heavy_minus_sign:                                                                                                 | The options for this request.                                                                                      |

### Response

**[*operations.PlatformAdminUsagePoolsUpdateResponse](../../models/operations/platformadminusagepoolsupdateresponse.md), error**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| apierrors.PlatformProblemDetailError   | 400, 401, 403, 404, 408, 409, 413, 429 | application/problem+json               |
| apierrors.PlatformProblemDetailError   | 500, 503                               | application/problem+json               |
| apierrors.APIError                     | 4XX, 5XX                               | \*/\*                                  |