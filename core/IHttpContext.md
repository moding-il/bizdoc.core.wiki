Methods

| Name | Usage
| -- | --
| string UserId | 
| string ById | On behalf of
| string LoggedId | Actual
| string ConnectionId | Device connection id
| LatLng? Location | Geo location
| long? Ip | IP address
| ClaimsPrincipal User | Authentication principal
| Impersonate()

## System

```c#
bool isSystem = _httpContext.User.IsSystem();
```
