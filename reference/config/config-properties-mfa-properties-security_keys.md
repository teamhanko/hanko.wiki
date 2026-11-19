## Version

`v3.2.0`


## security_keys Type

`object` ([security_keys](config-properties-mfa-properties-security_keys))

# security_keys Properties

| Property                                              | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                                 |
| :---------------------------------------------------- | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [attestation_preference](#attestation_preference)     | `string`  | Required | cannot be null | [Config](config-properties-mfa-properties-security_keys-properties-attestation_preference "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/mfa/properties/security_keys/properties/attestation_preference")     |
| [authenticator_attachment](#authenticator_attachment) | `string`  | Required | cannot be null | [Config](config-properties-mfa-properties-security_keys-properties-authenticator_attachment "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/mfa/properties/security_keys/properties/authenticator_attachment") |
| [enabled](#enabled)                                   | `boolean` | Required | cannot be null | [Config](config-properties-mfa-properties-security_keys-properties-enabled "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/mfa/properties/security_keys/properties/enabled")                                   |
| [limit](#limit)                                       | `integer` | Required | cannot be null | [Config](config-properties-mfa-properties-security_keys-properties-limit "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/mfa/properties/security_keys/properties/limit")                                       |
| [user_verification](#user_verification)               | `string`  | Required | cannot be null | [Config](config-properties-mfa-properties-security_keys-properties-user_verification "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/mfa/properties/security_keys/properties/user_verification")               |

## attestation_preference

`attestation_preference` is used to specify the preference regarding attestation conveyance during
credential generation.

`attestation_preference`

* is required

* cannot be null

### attestation_preference Type

`string`

### attestation_preference Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value        | Explanation |    |    |
| :----------- | :---------- | :- | :- |
| `"direct"`   |             |
| `"indirect"` |             |
| `"none"`     |             |

### attestation_preference Default Value

The default value is:

```json
"direct"
```

## authenticator_attachment

`authenticator_attachment`  is used to specify the preference regarding authenticator attachment during credential registration.

`authenticator_attachment`

* is required

* cannot be null

### authenticator_attachment Type

`string`

### authenticator_attachment Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value              | Explanation |    |    |
| :----------------- | :---------- | :- | :- |
| `"platform"`       |             |
| `"cross-platform"` |             |
| `"no_preference"`  |             |

### authenticator_attachment Default Value

The default value is:

```json
"cross-platform"
```

## enabled

`enabled` determines whether security keys are eligible for multi-factor-authentication.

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

## limit

'limit' determines the maximum number of security keys a user can register.

`limit`

* is required

* cannot be null

### limit Type

`integer`

### limit Default Value

The default value is:

```json
10
```

## user_verification

`user_verification` specifies the requirements regarding local authorization with an authenticator through
various authorization gesture modalities; for example, through a touch plus pin code,
password entry, or biometric recognition.

The setting applies to both WebAuthn registration and authentication ceremonies.

`user_verification`

* is required

* cannot be null

### user_verification Type

`string`

### user_verification Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value           | Explanation |    |    |
| :-------------- | :---------- | :- | :- |
| `"required"`    |             |
| `"preferred"`   |             |
| `"discouraged"` |             |

### user_verification Default Value

The default value is:

```json
"discouraged"
```
