## Version

`v3.0.5`


## timeouts Type

`object` ([timeouts](config-properties-webauthn-properties-timeouts))

# timeouts Properties

| Property                      | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                         |
| :---------------------------- | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [registration](#registration) | `integer` | Required | cannot be null | [Config](config-properties-webauthn-properties-timeouts-properties-registration "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/webauthn/properties/timeouts/properties/registration") |
| [login](#login)               | `integer` | Required | cannot be null | [Config](config-properties-webauthn-properties-timeouts-properties-login "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/webauthn/properties/timeouts/properties/login")               |

## registration

`registration` determines the time, in milliseconds, that the client is willing to wait for the credential
creation request to the WebAuthn API to complete.

`registration`

* is required

* cannot be null

### registration Type

`integer`

### registration Default Value

The default value is:

```json
600000
```

## login

`login` determines the time, in milliseconds, that the client is willing to wait for the credential
request to the WebAuthn API to complete.

`login`

* is required

* cannot be null

### login Type

`integer`

### login Default Value

The default value is:

```json
600000
```
