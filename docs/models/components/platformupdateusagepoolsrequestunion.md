# PlatformUpdateUsagePoolsRequestUnion

Partial update for pooled budget settings. Supply at least one of idp_group_updates, dedicated_rankings, or pooled_budget_default_actions.



## Supported Types

### PlatformUpdateUsagePoolsRequest1

```go
platformUpdateUsagePoolsRequestUnion := components.CreatePlatformUpdateUsagePoolsRequestUnionPlatformUpdateUsagePoolsRequest1(components.PlatformUpdateUsagePoolsRequest1{/* values here */})
```

### PlatformUpdateUsagePoolsRequest2

```go
platformUpdateUsagePoolsRequestUnion := components.CreatePlatformUpdateUsagePoolsRequestUnionPlatformUpdateUsagePoolsRequest2(components.PlatformUpdateUsagePoolsRequest2{/* values here */})
```

### PlatformUpdateUsagePoolsRequest3

```go
platformUpdateUsagePoolsRequestUnion := components.CreatePlatformUpdateUsagePoolsRequestUnionPlatformUpdateUsagePoolsRequest3(components.PlatformUpdateUsagePoolsRequest3{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch platformUpdateUsagePoolsRequestUnion.Type {
	case components.PlatformUpdateUsagePoolsRequestUnionTypePlatformUpdateUsagePoolsRequest1:
		// platformUpdateUsagePoolsRequestUnion.PlatformUpdateUsagePoolsRequest1 is populated
	case components.PlatformUpdateUsagePoolsRequestUnionTypePlatformUpdateUsagePoolsRequest2:
		// platformUpdateUsagePoolsRequestUnion.PlatformUpdateUsagePoolsRequest2 is populated
	case components.PlatformUpdateUsagePoolsRequestUnionTypePlatformUpdateUsagePoolsRequest3:
		// platformUpdateUsagePoolsRequestUnion.PlatformUpdateUsagePoolsRequest3 is populated
}
```
