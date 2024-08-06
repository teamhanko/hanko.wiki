# redis\_config Properties

| Property              | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                             |
| :-------------------- | :------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [address](#address)   | `string` | Required | cannot be null | [Config](hanko-properties-rate_limiter-properties-redis_config-properties-address "https://github.com/teamhanko/hanko/backend/config/config#/properties/rate_limiter/properties/redis_config/properties/address")   |
| [password](#password) | `string` | Optional | cannot be null | [Config](hanko-properties-rate_limiter-properties-redis_config-properties-password "https://github.com/teamhanko/hanko/backend/config/config#/properties/rate_limiter/properties/redis_config/properties/password") |

## address

`address` is the address of the redis instance in the form of `host[:port][/database]`.

`address`

* is required

* Type: `string`

* cannot be null

## password

`password` is the password for the redis instance.

`password`

* is optional

* Type: `string`

* cannot be null
