## Version

`v3.2.1`


## email Type

`object` ([email](config-properties-email))

# email Properties

| Property                                            | Type      | Required | Nullable       | Defined by                                                                                                                                                                                 |
| :-------------------------------------------------- | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [acquire_on_login](#acquire_on_login)               | `boolean` | Required | cannot be null | [Config](config-properties-email-properties-acquire_on_login "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/email/properties/acquire_on_login")               |
| [acquire_on_registration](#acquire_on_registration) | `boolean` | Required | cannot be null | [Config](config-properties-email-properties-acquire_on_registration "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/email/properties/acquire_on_registration") |
| [enabled](#enabled)                                 | `boolean` | Required | cannot be null | [Config](config-properties-email-properties-enabled "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/email/properties/enabled")                                 |
| [limit](#limit)                                     | `integer` | Required | cannot be null | [Config](config-properties-email-properties-limit "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/email/properties/limit")                                     |
| [max_length](#max_length)                           | `integer` | Required | cannot be null | [Config](config-properties-email-properties-max_length "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/email/properties/max_length")                           |
| [optional](#optional)                               | `boolean` | Required | cannot be null | [Config](config-properties-email-properties-optional "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/email/properties/optional")                               |
| [passcode_ttl](#passcode_ttl)                       | `integer` | Required | cannot be null | [Config](config-properties-email-properties-passcode_ttl "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/email/properties/passcode_ttl")                       |
| [passcode_charset](#passcode_charset)               | `string`  | Required | cannot be null | [Config](config-properties-email-properties-passcode_charset "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/email/properties/passcode_charset")               |
| [require_verification](#require_verification)       | `boolean` | Required | cannot be null | [Config](config-properties-email-properties-require_verification "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/email/properties/require_verification")       |
| [use_as_login_identifier](#use_as_login_identifier) | `boolean` | Required | cannot be null | [Config](config-properties-email-properties-use_as_login_identifier "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/email/properties/use_as_login_identifier") |
| [use_for_authentication](#use_for_authentication)   | `boolean` | Required | cannot be null | [Config](config-properties-email-properties-use_for_authentication "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/email/properties/use_for_authentication")   |

## acquire_on_login

`acquire_on_login` determines whether users, provided that they do not already have registered an email,
are prompted to provide an email on login.

`acquire_on_login`

* is required

* cannot be null

### acquire_on_login Type

`boolean`

### acquire_on_login Default Value

The default value is:

```json
false
```

## acquire_on_registration

`acquire_on_registration` determines whether users are prompted to provide an email on registration.

`acquire_on_registration`

* is required

* cannot be null

### acquire_on_registration Type

`boolean`

### acquire_on_registration Default Value

The default value is:

```json
true
```

## enabled

`enabled` determines whether emails are enabled.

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

'limit' determines the maximum number of emails a user can register.

`limit`

* is required

* cannot be null

### limit Type

`integer`

### limit Default Value

The default value is:

```json
5
```

## max_length

`max_length` specifies the maximum allowed length of an email address.

`max_length`

* is required

* cannot be null

### max_length Type

`integer`

### max_length Default Value

The default value is:

```json
100
```

## optional

`optional` determines whether users must provide an email when prompted.
There must always be at least one email address associated with an account. The primary email address cannot be
deleted if emails are required (`optional`: false\`).

`optional`

* is required

* cannot be null

### optional Type

`boolean`

### optional Default Value

The default value is:

```json
false
```

## passcode_ttl

`passcode_ttl` specifies, in seconds, how long a passcode is valid for.

`passcode_ttl`

* is required

* cannot be null

### passcode_ttl Type

`integer`

### passcode_ttl Default Value

The default value is:

```json
300
```

## passcode_charset

`passcode_charset` specifies the characters that can be used in passcodes.
`passcode_charset` specifies the characters that can be used in passcodes.
E.g. `numeric` allows only numbers, `alphanumeric` allows both numbers and letters. `static` returns always the same passcode 123456, it SHOULD ONLY BE USED FOR DEVELOPMENT/DEBUG/TESTING PURPOSES.

`passcode_charset`

* is required

* cannot be null

### passcode_charset Type

`string`

### passcode_charset Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value            | Explanation |    |    |
| :--------------- | :---------- | :- | :- |
| `"numeric"`      |             |
| `"alphanumeric"` |             |
| `"static"`       |             |

### passcode_charset Default Value

The default value is:

```json
"numeric"
```

## require_verification

`require_verification` determines whether newly created emails must be verified by providing a passcode sent
to respective address.

`require_verification`

* is required

* cannot be null

### require_verification Type

`boolean`

### require_verification Default Value

The default value is:

```json
true
```

## use_as_login_identifier

`use_as_login_identifier` determines whether emails can be used as an identifier on login.

`use_as_login_identifier`

* is required

* cannot be null

### use_as_login_identifier Type

`boolean`

### use_as_login_identifier Default Value

The default value is:

```json
true
```

## use_for_authentication

`user_for_authentication` determines whether users can log in by providing an email address and subsequently
providing a passcode sent to the given email address.

`use_for_authentication`

* is required

* cannot be null

### use_for_authentication Type

`boolean`

### use_for_authentication Default Value

The default value is:

```json
true
```
