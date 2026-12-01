## Version

`v3.2.1`


## rate_limiter Type

`object` ([rate_limiter](config-properties-rate_limiter))

# rate_limiter Properties

| Property                            | Type      | Required | Nullable       | Defined by                                                                                                                                                                               |
| :---------------------------------- | :-------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [enabled](#enabled)                 | `boolean` | Optional | cannot be null | [Config](config-properties-rate_limiter-properties-enabled "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/rate_limiter/properties/enabled")                 |
| [store](#store)                     | `string`  | Optional | cannot be null | [Config](config-properties-rate_limiter-properties-store "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/rate_limiter/properties/store")                     |
| [redis_config](#redis_config)       | `object`  | Optional | cannot be null | [Config](config-properties-rate_limiter-properties-redis_config "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/rate_limiter/properties/redis_config")       |
| [passcode_limits](#passcode_limits) | `object`  | Optional | cannot be null | [Config](config-properties-rate_limiter-properties-passcode_limits "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/rate_limiter/properties/passcode_limits") |
| [otp_limits](#otp_limits)           | `object`  | Optional | cannot be null | [Config](config-properties-rate_limiter-properties-otp_limits "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/rate_limiter/properties/otp_limits")           |
| [password_limits](#password_limits) | `object`  | Optional | cannot be null | [Config](config-properties-rate_limiter-properties-password_limits "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/rate_limiter/properties/password_limits") |
| [token_limits](#token_limits)       | `object`  | Optional | cannot be null | [Config](config-properties-rate_limiter-properties-token_limits "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/rate_limiter/properties/token_limits")       |

## enabled

`enabled` controls whether rate limiting is enabled or disabled.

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

`store` sets the store for the rate limiter. When you have multiple instances of Hanko running, it is recommended to use
the `redis` store because otherwise your instances each have their own states.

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

`redis_config` configures connection to a redis instance.
Required if `store` is set to `redis`

`redis_config`

* is optional

* cannot be null

### redis_config Type

`object` ([Details](config-properties-rate_limiter-properties-redis_config))

## passcode_limits

`passcode_limits` controls rate limits for passcode operations.

`passcode_limits`

* is optional

* cannot be null

### passcode_limits Type

`object` ([Details](config-properties-rate_limiter-properties-passcode_limits))

## otp_limits

`otp_limits` controls rate limits for OTP login attempts.

`otp_limits`

* is optional

* cannot be null

### otp_limits Type

`object` ([Details](config-properties-rate_limiter-properties-otp_limits))

## password_limits

`password_limits` controls rate limits for password login operations.

`password_limits`

* is optional

* cannot be null

### password_limits Type

`object` ([Details](config-properties-rate_limiter-properties-password_limits))

## token_limits

`token_limits` controls rate limits for token exchange operations.

`token_limits`

* is optional

* cannot be null

### token_limits Type

`object` ([Details](config-properties-rate_limiter-properties-token_limits))
