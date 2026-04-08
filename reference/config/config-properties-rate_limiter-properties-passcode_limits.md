## Version

`v2.6.0`


## passcode\_limits Type

`object` ([Details](config-properties-rate_limiter-properties-passcode_limits))

# passcode\_limits Properties

| Property              | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                       |
| :-------------------- | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [tokens](#tokens)     | `integer` | Required | cannot be null | [Config](config-properties-rate_limiter-properties-passcode_limits-properties-tokens "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/rate_limiter/properties/passcode_limits/properties/tokens")     |
| [interval](#interval) | `string`  | Required | cannot be null | [Config](config-properties-rate_limiter-properties-passcode_limits-properties-interval "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/rate_limiter/properties/passcode_limits/properties/interval") |

## tokens

`tokens` determines how many operations/requests can occur in the given `interval`.

`tokens`

* is required

* cannot be null

### tokens Type

`integer`

### tokens Default Value

The default value is:

```json
3
```

## interval

`interval` determines when to reset the token interval.
It must be a (possibly signed) sequence of decimal
numbers, each with optional fraction and a unit suffix, such as "300ms", "-1.5h" or "2h45m".
Valid time units are "ns", "us" (or "µs"), "ms", "s", "m", "h".

`interval`

* is required

* cannot be null

### interval Type

`string`

### interval Default Value

The default value is:

```json
"1m"
```
