## Version

`v2.4.2`


## email Type

`object` ([email](config-properties-email))

# email Properties

| Property                                               | Type      | Required | Nullable       | Defined by                                                                                                                                                                                 |
| :----------------------------------------------------- | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [acquire\_on\_login](#acquire_on_login)                | `boolean` | Optional | cannot be null | [Config](config-properties-email-properties-acquire_on_login "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email/properties/acquire_on_login")               |
| [acquire\_on\_registration](#acquire_on_registration)  | `boolean` | Optional | cannot be null | [Config](config-properties-email-properties-acquire_on_registration "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email/properties/acquire_on_registration") |
| [enabled](#enabled)                                    | `boolean` | Optional | cannot be null | [Config](config-properties-email-properties-enabled "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email/properties/enabled")                                 |
| [limit](#limit)                                        | `integer` | Optional | cannot be null | [Config](config-properties-email-properties-limit "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email/properties/limit")                                     |
| [max\_length](#max_length)                             | `integer` | Optional | cannot be null | [Config](config-properties-email-properties-max_length "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email/properties/max_length")                           |
| [optional](#optional)                                  | `boolean` | Optional | cannot be null | [Config](config-properties-email-properties-optional "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email/properties/optional")                               |
| [passcode\_ttl](#passcode_ttl)                         | `integer` | Optional | cannot be null | [Config](config-properties-email-properties-passcode_ttl "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email/properties/passcode_ttl")                       |
| [passcode\_charset](#passcode_charset)                 | `string`  | Optional | cannot be null | [Config](config-properties-email-properties-passcode_charset "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email/properties/passcode_charset")               |
| [require\_verification](#require_verification)         | `boolean` | Optional | cannot be null | [Config](config-properties-email-properties-require_verification "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email/properties/require_verification")       |
| [use\_as\_login\_identifier](#use_as_login_identifier) | `boolean` | Optional | cannot be null | [Config](config-properties-email-properties-use_as_login_identifier "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email/properties/use_as_login_identifier") |
| [use\_for\_authentication](#use_for_authentication)    | `boolean` | Optional | cannot be null | [Config](config-properties-email-properties-use_for_authentication "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email/properties/use_for_authentication")   |

## acquire\_on\_login

`acquire_on_login` determines whether users, provided that they do not already have registered an email,
are prompted to provide an email on login.

`acquire_on_login`

* is optional

* cannot be null

### acquire\_on\_login Type

`boolean`

### acquire\_on\_login Default Value

The default value is:

```json
false
```

## acquire\_on\_registration

`acquire_on_registration` determines whether users are prompted to provide an email on registration.

`acquire_on_registration`

* is optional

* cannot be null

### acquire\_on\_registration Type

`boolean`

### acquire\_on\_registration Default Value

The default value is:

```json
true
```

## enabled

`enabled` determines whether emails are enabled.

`enabled`

* is optional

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

* is optional

* cannot be null

### limit Type

`integer`

### limit Default Value

The default value is:

```json
5
```

## max\_length

`max_length` specifies the maximum allowed length of an email address.

`max_length`

* is optional

* cannot be null

### max\_length Type

`integer`

### max\_length Default Value

The default value is:

```json
100
```

## optional

`optional` determines whether users must provide an email when prompted.
There must always be at least one email address associated with an account. The primary email address cannot be
deleted if emails are required (`optional`: false\`).

`optional`

* is optional

* cannot be null

### optional Type

`boolean`

### optional Default Value

The default value is:

```json
false
```

## passcode\_ttl

`passcode_ttl` specifies, in seconds, how long a passcode is valid for.

`passcode_ttl`

* is optional

* cannot be null

### passcode\_ttl Type

`integer`

### passcode\_ttl Default Value

The default value is:

```json
300
```

## passcode\_charset

`passcode_charset` specifies the characters that can be used in passcodes.
E.g. `numeric` allows only numbers, `alphanumeric` allows both numbers and letters.

`passcode_charset`

* is optional

* cannot be null

### passcode\_charset Type

`string`

### passcode\_charset Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value            | Explanation |
| :--------------- | :---------- |
| `"numeric"`      |             |
| `"alphanumeric"` |             |

### passcode\_charset Default Value

The default value is:

```json
"numeric"
```

## require\_verification

`require_verification` determines whether newly created emails must be verified by providing a passcode sent
to respective address.

`require_verification`

* is optional

* cannot be null

### require\_verification Type

`boolean`

### require\_verification Default Value

The default value is:

```json
true
```

## use\_as\_login\_identifier

`use_as_login_identifier` determines whether emails can be used as an identifier on login.

`use_as_login_identifier`

* is optional

* cannot be null

### use\_as\_login\_identifier Type

`boolean`

### use\_as\_login\_identifier Default Value

The default value is:

```json
true
```

## use\_for\_authentication

`user_for_authentication` determines whether users can log in by providing an email address and subsequently
providing a passcode sent to the given email address.

`use_for_authentication`

* is optional

* cannot be null

### use\_for\_authentication Type

`boolean`

### use\_for\_authentication Default Value

The default value is:

```json
true
```
