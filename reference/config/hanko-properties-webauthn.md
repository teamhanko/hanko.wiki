# webauthn Properties

| Property                                 | Type      | Required | Nullable       | Defined by                                                                                                                                                                       |
| :--------------------------------------- | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [relying\_party](#relying_party)         | `object`  | Optional | cannot be null | [Config](hanko-properties-webauthn-properties-relying_party "https://github.com/teamhanko/hanko/backend/config/config#/properties/webauthn/properties/relying_party")         |
| [timeout](#timeout)                      | `integer` | Optional | cannot be null | [Config](hanko-properties-webauthn-properties-timeout "https://github.com/teamhanko/hanko/backend/config/config#/properties/webauthn/properties/timeout")                     |
| [timeouts](#timeouts)                    | `object`  | Optional | cannot be null | [Config](hanko-properties-webauthn-properties-timeouts "https://github.com/teamhanko/hanko/backend/config/config#/properties/webauthn/properties/timeouts")                   |
| [user\_verification](#user_verification) | `string`  | Optional | cannot be null | [Config](hanko-properties-webauthn-properties-user_verification "https://github.com/teamhanko/hanko/backend/config/config#/properties/webauthn/properties/user_verification") |

## relying\_party



`relying_party`

* is optional

* Type: `object` ([relying\_party](hanko-properties-webauthn-properties-relying_party))

* cannot be null

## timeout

Deprecated, use `timeouts` instead.

`timeout`

* is optional

* Type: `integer`

* cannot be null

### timeout Default Value

The default value is:

```json
60000
```

## timeouts

`timeouts` specifies the timeouts for passkey/WebAuthn registration and login.

`timeouts`

* is optional

* Type: `object` ([timeouts](hanko-properties-webauthn-properties-timeouts))

* cannot be null

## user\_verification

Deprecated, use `passkey.user_verification` instead

`user_verification`

* is optional

* Type: `string`

* cannot be null

### user\_verification Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value           | Explanation |
| :-------------- | :---------- |
| `"required"`    |             |
| `"preferred"`   |             |
| `"discouraged"` |             |

### user\_verification Default Value

The default value is:

```json
"preferred"
```
