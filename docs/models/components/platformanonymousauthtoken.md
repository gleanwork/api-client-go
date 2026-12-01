# PlatformAnonymousAuthToken

A short-lived auth token for anonymous external search.


## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `Token`                                                                    | `string`                                                                   | :heavy_check_mark:                                                         | The auth token. Treat it as a secret until it expires, and do not log it.<br/> |
| `ExpiresAt`                                                                | [time.Time](https://pkg.go.dev/time#Time)                                  | :heavy_check_mark:                                                         | When the auth token expires.                                               |