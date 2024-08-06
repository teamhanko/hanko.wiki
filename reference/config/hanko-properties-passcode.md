# passcode Properties

| Property        | Type      | Required | Nullable       | Defined by                                                                                                                                               |
| :-------------- | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [email](#email) | `object`  | Optional | cannot be null | [Config](hanko-properties-passcode-properties-email "https://github.com/teamhanko/hanko/backend/config/config#/properties/passcode/properties/email") |
| [ttl](#ttl)     | `integer` | Optional | cannot be null | [Config](hanko-properties-passcode-properties-ttl "https://github.com/teamhanko/hanko/backend/config/config#/properties/passcode/properties/ttl")     |
| [smtp](#smtp)   | `object`  | Optional | cannot be null | [Config](hanko-properties-passcode-properties-smtp "https://github.com/teamhanko/hanko/backend/config/config#/properties/passcode/properties/smtp")   |

## email

Deprecated. See child properties for suggested replacements.

`email`

* is optional

* Type: `object` ([Details](hanko-properties-passcode-properties-email))

* cannot be null

## ttl

Deprecated. Use `email.passcode_ttl` instead.

`ttl`

* is optional

* Type: `integer`

* cannot be null

### ttl Default Value

The default value is:

```json
300
```

## smtp

Deprecated. Use `email_delivery.smtp` instead.

`smtp`

* is optional

* Type: `object` ([Details](hanko-properties-passcode-properties-smtp))

* cannot be null
