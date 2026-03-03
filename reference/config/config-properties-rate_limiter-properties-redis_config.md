## Version

`v2.5.0`


## redis\_config Type

`object` ([Details](config-properties-rate_limiter-properties-redis_config))

# redis\_config Properties

| Property              | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                 |
| :-------------------- | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [address](#address)   | `string` | Required | cannot be null | [Config](config-properties-rate_limiter-properties-redis_config-properties-address "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/rate_limiter/properties/redis_config/properties/address")   |
| [password](#password) | Merged   | Optional | cannot be null | [Config](config-properties-rate_limiter-properties-redis_config-properties-password "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/rate_limiter/properties/redis_config/properties/password") |

## address

`address` is the address of the redis instance in the form of `host[:port][/database]`.

`address`

* is required

* cannot be null

### address Type

`string`

## password

`password` is the password for the redis instance.

`password`

* is optional

* cannot be null

### password Type

merged type ([Details](config-properties-rate_limiter-properties-redis_config-properties-password))

any of

* [Untitled string in Config](config-properties-rate_limiter-properties-redis_config-properties-password-anyof-0 "check type definition")

* [Untitled null in Config](config-properties-rate_limiter-properties-redis_config-properties-password-anyof-1 "check type definition")
