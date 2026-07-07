## Version

`v3.0.4`


## webauthn Type

`object` ([webauthn](config-properties-webauthn))

# webauthn Properties

| Property                         | Type     | Required | Nullable       | Defined by                                                                                                                                                                   |
| :------------------------------- | :------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [relying\_party](#relying_party) | `object` | Required | cannot be null | [Config](config-properties-webauthn-properties-relying_party "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/webauthn/properties/relying_party") |
| [timeouts](#timeouts)            | `object` | Required | cannot be null | [Config](config-properties-webauthn-properties-timeouts "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/webauthn/properties/timeouts")           |

## relying\_party



`relying_party`

* is required

* cannot be null

### relying\_party Type

`object` ([relying\_party](config-properties-webauthn-properties-relying_party))

## timeouts

`timeouts` specifies the timeouts for passkey/WebAuthn registration and login.

`timeouts`

* is required

* cannot be null

### timeouts Type

`object` ([timeouts](config-properties-webauthn-properties-timeouts))
