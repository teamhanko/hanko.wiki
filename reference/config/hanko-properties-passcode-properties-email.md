# email Properties

| Property                       | Type     | Required | Nullable       | Defined by                                                                                                                                                                                               |
| :----------------------------- | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [from\_address](#from_address) | `string` | Optional | cannot be null | [Config](hanko-properties-passcode-properties-email-properties-from_address "https://github.com/teamhanko/hanko/backend/config/config#/properties/passcode/properties/email/properties/from_address") |
| [from\_name](#from_name)       | `string` | Optional | cannot be null | [Config](hanko-properties-passcode-properties-email-properties-from_name "https://github.com/teamhanko/hanko/backend/config/config#/properties/passcode/properties/email/properties/from_name")       |

## from\_address

Deprecated. Use `email_delivery.from_address` instead.

`from_address`

* is optional

* Type: `string`

* cannot be null

### from\_address Default Value

The default value is:

```json
"passcode@hanko.io"
```

## from\_name

Deprecated. Use `email_delivery.from_name` instead.

`from_name`

* is optional

* Type: `string`

* cannot be null

### from\_name Default Value

The default value is:

```json
"Hanko"
```
