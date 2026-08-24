## Version

`v3.0.5`


## relying\_party Type

`object` ([relying\_party](config-properties-webauthn-properties-relying_party))

# relying\_party Properties

| Property                       | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                   |
| :----------------------------- | :------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [display\_name](#display_name) | `string` | Required | cannot be null | [Config](config-properties-webauthn-properties-relying_party-properties-display_name "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/webauthn/properties/relying_party/properties/display_name") |
| [id](#id)                      | `string` | Required | cannot be null | [Config](config-properties-webauthn-properties-relying_party-properties-id "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/webauthn/properties/relying_party/properties/id")                     |
| [origins](#origins)            | `array`  | Required | cannot be null | [Config](config-properties-webauthn-properties-relying_party-properties-origins "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/webauthn/properties/relying_party/properties/origins")           |

## display\_name

`display_name` is the service's name that some WebAuthn Authenticators will display to the user during registration
and authentication ceremonies.

`display_name`

* is required

* cannot be null

### display\_name Type

`string`

### display\_name Default Value

The default value is:

```json
"Hanko Authentication Service"
```

## id

`id` is the [effective domain](https://html.spec.whatwg.org/multipage/browsers.html#concept-origin-effective-domain)
the passkey/WebAuthn credentials will be bound to.

`id`

* is required

* cannot be null

### id Type

`string`

### id Default Value

The default value is:

```json
"localhost"
```

## origins

`origins` is a list of origins for which passkeys/WebAuthn credentials will be accepted by the server. Must
include the protocol and can only be the effective domain, or a registrable domain suffix of the effective
domain, as specified in the [`id`](#id). Except for `localhost`, the protocol **must** always be `https` for
passkeys/WebAuthn to work. IP Addresses will not work.

For an Android application the origin must be the base64 url encoded SHA256 fingerprint of the signing
certificate.

`origins`

* is required

* cannot be null

### origins Type

`string[]`

### origins Constraints

**minimum number of items**: the minimum number of items for this array is: `1`

### origins Default Value

The default value is:

```json
[
  "http://localhost:8888"
]
```
