## Version

`v1.2.0`


## mfa Type

`object` ([mfa](config-properties-mfa))

# mfa Properties

| Property                                              | Type      | Required | Nullable       | Defined by                                                                                                                                                                          |
| :---------------------------------------------------- | :-------- | :------- | :------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [acquire\_on\_login](#acquire_on_login)               | `boolean` | Required | cannot be null | [Config](config-properties-mfa-properties-acquire_on_login "https://github.com/teamhanko/hanko/backend/config/config#/properties/mfa/properties/acquire_on_login")               |
| [acquire\_on\_registration](#acquire_on_registration) | `boolean` | Required | cannot be null | [Config](config-properties-mfa-properties-acquire_on_registration "https://github.com/teamhanko/hanko/backend/config/config#/properties/mfa/properties/acquire_on_registration") |
| [enabled](#enabled)                                   | `boolean` | Required | cannot be null | [Config](config-properties-mfa-properties-enabled "https://github.com/teamhanko/hanko/backend/config/config#/properties/mfa/properties/enabled")                                 |
| [optional](#optional)                                 | `boolean` | Required | cannot be null | [Config](config-properties-mfa-properties-optional "https://github.com/teamhanko/hanko/backend/config/config#/properties/mfa/properties/optional")                               |
| [security\_keys](#security_keys)                      | `object`  | Optional | cannot be null | [Config](config-properties-mfa-properties-security_keys "https://github.com/teamhanko/hanko/backend/config/config#/properties/mfa/properties/security_keys")                     |
| [totp](#totp)                                         | `object`  | Optional | cannot be null | [Config](config-properties-mfa-properties-totp "https://github.com/teamhanko/hanko/backend/config/config#/properties/mfa/properties/totp")                                       |

## acquire\_on\_login

`acquire_on_login` configures if users are prompted creating an MFA credential on login.

`acquire_on_login`

* is required

* cannot be null

### acquire\_on\_login Type

`boolean`

## acquire\_on\_registration

`acquire_on_registration` configures if users are prompted creating an MFA credential on registration.

`acquire_on_registration`

* is required

* cannot be null

### acquire\_on\_registration Type

`boolean`

### acquire\_on\_registration Default Value

The default value is:

```json
true
```

## enabled

`enabled` determines whether multi-factor-authentication is enabled.

`enabled`

* is required

* cannot be null

### enabled Type

`boolean`

### enabled Default Value

The default value is:

```json
true
```

## optional

`optional` determines whether users must create an MFA credential when prompted. The MFA credential cannot be
deleted if multi-factor-authentication is required (`optional: false`).

`optional`

* is required

* cannot be null

### optional Type

`boolean`

### optional Default Value

The default value is:

```json
true
```

## security\_keys

`security_keys` configures security key settings for multi-factor-authentication

`security_keys`

* is optional

* cannot be null

### security\_keys Type

`object` ([security\_keys](config-properties-mfa-properties-security_keys))

## totp

`totp` configures the TOTP (Time-Based One-Time-Password) method for multi-factor-authentication.

`totp`

* is optional

* cannot be null

### totp Type

`object` ([totp](config-properties-mfa-properties-totp))
