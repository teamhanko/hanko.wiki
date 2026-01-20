## Version

`v2.4.0`


## timeouts Type

`object` ([timeouts](config-properties-webauthn-properties-timeouts))

# timeouts Properties

| Property                      | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                         |
| :---------------------------- | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [registration](#registration) | `integer` | Optional | cannot be null | [Config](config-properties-webauthn-properties-timeouts-properties-registration "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/webauthn/properties/timeouts/properties/registration") |
| [login](#login)               | `integer` | Optional | cannot be null | [Config](config-properties-webauthn-properties-timeouts-properties-login "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/webauthn/properties/timeouts/properties/login")               |

## registration

`registration` determines the time, in milliseconds, that the client is willing to wait for the credential
creation request to the WebAuthn API to complete.

`registration`

* is optional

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

* is optional

* cannot be null

### login Type

`integer`

### login Default Value

The default value is:

```json
600000
```
