# rate\_limiter Properties

| Property                             | Type      | Required | Nullable       | Defined by                                                                                                                                                                           |
| :----------------------------------- | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [enabled](#enabled)                  | `boolean` | Optional | cannot be null | [Config](hanko-properties-rate_limiter-properties-enabled "https://github.com/teamhanko/hanko/backend/config/config#/properties/rate_limiter/properties/enabled")                 |
| [store](#store)                      | `string`  | Optional | cannot be null | [Config](hanko-properties-rate_limiter-properties-store "https://github.com/teamhanko/hanko/backend/config/config#/properties/rate_limiter/properties/store")                     |
| [redis\_config](#redis_config)       | `object`  | Optional | cannot be null | [Config](hanko-properties-rate_limiter-properties-redis_config "https://github.com/teamhanko/hanko/backend/config/config#/properties/rate_limiter/properties/redis_config")       |
| [passcode\_limits](#passcode_limits) | `object`  | Optional | cannot be null | [Config](hanko-properties-rate_limiter-properties-passcode_limits "https://github.com/teamhanko/hanko/backend/config/config#/properties/rate_limiter/properties/passcode_limits") |
| [password\_limits](#password_limits) | `object`  | Optional | cannot be null | [Config](hanko-properties-rate_limiter-properties-password_limits "https://github.com/teamhanko/hanko/backend/config/config#/properties/rate_limiter/properties/password_limits") |
| [token\_limits](#token_limits)       | `object`  | Optional | cannot be null | [Config](hanko-properties-rate_limiter-properties-token_limits "https://github.com/teamhanko/hanko/backend/config/config#/properties/rate_limiter/properties/token_limits")       |

## enabled

`enabled` controls whether rate limiting is enabled or disabled.

`enabled`

* is optional

* Type: `boolean`

* cannot be null

### enabled Default Value

The default value is:

```json
true
```

## store

`store` sets the store for the rate limiter. When you have multiple instances of Hanko running, it is recommended to use
the `redis` store because otherwise your instances each have their own states.

`store`

* is optional

* Type: `string`

* cannot be null

### store Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value         | Explanation |
| :------------ | :---------- |
| `"in_memory"` |             |
| `"redis"`     |             |

### store Default Value

The default value is:

```json
"in_memory"
```

## redis\_config

`redis_config` configures connection to a redis instance.
Required if `store` is set to `redis`

`redis_config`

* is optional

* Type: `object` ([Details](hanko-properties-rate_limiter-properties-redis_config))

* cannot be null

## passcode\_limits

`passcode_limits` controls rate limits for passcode operations.

`passcode_limits`

* is optional

* Type: `object` ([Details](hanko-properties-rate_limiter-properties-passcode_limits))

* cannot be null

## password\_limits

`password_limits` controls rate limits for password login operations.

`password_limits`

* is optional

* Type: `object` ([Details](hanko-properties-rate_limiter-properties-password_limits))

* cannot be null

## token\_limits

`token_limits` controls rate limits for token exchange operations.

`token_limits`

* is optional

* Type: `object` ([Details](hanko-properties-rate_limiter-properties-token_limits))

* cannot be null
