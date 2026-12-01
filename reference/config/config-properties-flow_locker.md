## Version

`v3.2.1`


## flow_locker Type

`object` ([Details](config-properties-flow_locker))

# flow_locker Properties

| Property                      | Type      | Required | Nullable       | Defined by                                                                                                                                                                       |
| :---------------------------- | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [enabled](#enabled)           | `boolean` | Optional | cannot be null | [Config](config-properties-flow_locker-properties-enabled "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/flow_locker/properties/enabled")           |
| [store](#store)               | `string`  | Optional | cannot be null | [Config](config-properties-flow_locker-properties-store "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/flow_locker/properties/store")               |
| [redis_config](#redis_config) | `object`  | Optional | cannot be null | [Config](config-properties-flow_locker-properties-redis_config "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/flow_locker/properties/redis_config") |
| [ttl](#ttl)                   | `string`  | Optional | cannot be null | [Config](config-properties-flow_locker-properties-ttl "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/flow_locker/properties/ttl")                   |

## enabled

`enabled` controls whether flow locking is enabled

`enabled`

* is optional

* cannot be null

### enabled Type

`boolean`

### enabled Default Value

The default value is:

```json
true
```

## store

`store` sets the backend for the flow locker

`store`

* is optional

* cannot be null

### store Type

`string`

### store Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value         | Explanation |    |    |
| :------------ | :---------- | :- | :- |
| `"in_memory"` |             |
| `"redis"`     |             |

### store Default Value

The default value is:

```json
"in_memory"
```

## redis_config

`redis_config` configures connection to a redis instance
Required if `store` is set to `redis`

`redis_config`

* is optional

* cannot be null

### redis_config Type

`object` ([Details](config-properties-flow_locker-properties-redis_config))

## ttl

`ttl` is the lock timeout (for Redis only)

`ttl`

* is optional

* cannot be null

### ttl Type

`string`

### ttl Default Value

The default value is:

```json
"30s"
```
