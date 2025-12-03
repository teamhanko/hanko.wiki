## Version

`v2.3.0`


## server\_side Type

`object` ([Details](config-properties-session-properties-server_side))

# server\_side Properties

| Property            | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                   |
| :------------------ | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [enabled](#enabled) | `boolean` | Optional | cannot be null | [Config](config-properties-session-properties-server_side-properties-enabled "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/session/properties/server_side/properties/enabled") |
| [limit](#limit)     | `integer` | Optional | cannot be null | [Config](config-properties-session-properties-server_side-properties-limit "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/session/properties/server_side/properties/limit")     |

## enabled

`enabled` determines whether server-side sessions are enabled.

NOTE: When enabled the session endpoint must be used in order to check if a session is still valid.

`enabled`

* is optional

* cannot be null

### enabled Type

`boolean`

### enabled Default Value

The default value is:

```json
false
```

## limit

`limit` determines the maximum number of server-side sessions a user can have. When the limit is exceeded,
older sessions are invalidated.

`limit`

* is optional

* cannot be null

### limit Type

`integer`

### limit Default Value

The default value is:

```json
100
```
