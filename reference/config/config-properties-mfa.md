## Version

`v2.6.0`


## mfa Type

`object` ([mfa](config-properties-mfa))

# mfa Properties

| Property                                                                     | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                 |
| :--------------------------------------------------------------------------- | :-------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [acquire\_on\_login](#acquire_on_login)                                      | `boolean` | Required | cannot be null | [Config](config-properties-mfa-properties-acquire_on_login "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/mfa/properties/acquire_on_login")                                   |
| [acquire\_on\_registration](#acquire_on_registration)                        | `boolean` | Required | cannot be null | [Config](config-properties-mfa-properties-acquire_on_registration "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/mfa/properties/acquire_on_registration")                     |
| [device\_trust\_cookie\_name](#device_trust_cookie_name)                     | `string`  | Optional | cannot be null | [Config](config-properties-mfa-properties-device_trust_cookie_name "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/mfa/properties/device_trust_cookie_name")                   |
| [device\_trust\_duration](#device_trust_duration)                            | `string`  | Required | cannot be null | [Config](config-properties-mfa-properties-device_trust_duration "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/mfa/properties/device_trust_duration")                         |
| [device\_trust\_max\_users\_per\_device](#device_trust_max_users_per_device) | `integer` | Optional | cannot be null | [Config](config-properties-mfa-properties-device_trust_max_users_per_device "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/mfa/properties/device_trust_max_users_per_device") |
| [device\_trust\_policy](#device_trust_policy)                                | `string`  | Optional | cannot be null | [Config](config-properties-mfa-properties-device_trust_policy "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/mfa/properties/device_trust_policy")                             |
| [enabled](#enabled)                                                          | `boolean` | Required | cannot be null | [Config](config-properties-mfa-properties-enabled "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/mfa/properties/enabled")                                                     |
| [optional](#optional)                                                        | `boolean` | Required | cannot be null | [Config](config-properties-mfa-properties-optional "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/mfa/properties/optional")                                                   |
| [security\_keys](#security_keys)                                             | `object`  | Optional | cannot be null | [Config](config-properties-mfa-properties-security_keys "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/mfa/properties/security_keys")                                         |
| [totp](#totp)                                                                | `object`  | Optional | cannot be null | [Config](config-properties-mfa-properties-totp "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/mfa/properties/totp")                                                           |

## acquire\_on\_login

`acquire_on_login` configures if users are prompted creating an MFA credential on login.

`acquire_on_login`

* is required

* cannot be null

### acquire\_on\_login Type

`boolean`

### acquire\_on\_login Default Value

The default value is:

```json
false
```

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

## device\_trust\_cookie\_name

`device_trust_cookie_name` is the name of the cookie used to store the token of a trusted device.

`device_trust_cookie_name`

* is optional

* cannot be null

### device\_trust\_cookie\_name Type

`string`

### device\_trust\_cookie\_name Default Value

The default value is:

```json
"hanko_device_token"
```

## device\_trust\_duration

`device_trust_duration` configures the duration a device remains trusted after authentication; once expired, the
user must reauthenticate with MFA.

`device_trust_duration`

* is required

* cannot be null

### device\_trust\_duration Type

`string`

### device\_trust\_duration Default Value

The default value is:

```json
"720h"
```

## device\_trust\_max\_users\_per\_device

`device_trust_max_users_per_device` limits how many users can have device trust on a single device/browser.
Oldest entries are removed when the limit is exceeded. This allows multiple users to trust the same device
without overwriting each other's trust tokens.

`device_trust_max_users_per_device`

* is optional

* cannot be null

### device\_trust\_max\_users\_per\_device Type

`integer`

### device\_trust\_max\_users\_per\_device Default Value

The default value is:

```json
20
```

## device\_trust\_policy

`device_trust_policy` determines the conditions under which a device or browser is considered trusted, allowing
MFA to be skipped for subsequent logins.

`device_trust_policy`

* is optional

* cannot be null

### device\_trust\_policy Type

`string`

### device\_trust\_policy Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value      | Explanation                                                                                                   |
| :--------- | :------------------------------------------------------------------------------------------------------------ |
| `"always"` | Devices are trusted without user consent until the trust expires, so MFA is skipped during subsequent logins. |
| `"prompt"` | The user can choose to trust the current device to skip MFA for subsequent logins.                            |
| `"never"`  | Devices are considered untrusted, so MFA is required for each login.                                          |

### device\_trust\_policy Default Value

The default value is:

```json
"prompt"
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
