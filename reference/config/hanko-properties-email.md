# email Properties

| Property                                               | Type      | Required | Nullable       | Defined by                                                                                                                                                                             |
| :----------------------------------------------------- | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [acquire\_on\_login](#acquire_on_login)                | `boolean` | Optional | cannot be null | [Config](hanko-properties-email-properties-acquire_on_login "https://github.com/teamhanko/hanko/backend/config/config#/properties/email/properties/acquire_on_login")               |
| [acquire\_on\_registration](#acquire_on_registration)  | `boolean` | Optional | cannot be null | [Config](hanko-properties-email-properties-acquire_on_registration "https://github.com/teamhanko/hanko/backend/config/config#/properties/email/properties/acquire_on_registration") |
| [enabled](#enabled)                                    | `boolean` | Optional | cannot be null | [Config](hanko-properties-email-properties-enabled "https://github.com/teamhanko/hanko/backend/config/config#/properties/email/properties/enabled")                                 |
| [limit](#limit)                                        | `integer` | Optional | cannot be null | [Config](hanko-properties-email-properties-limit "https://github.com/teamhanko/hanko/backend/config/config#/properties/email/properties/limit")                                     |
| [max\_length](#max_length)                             | `integer` | Optional | cannot be null | [Config](hanko-properties-email-properties-max_length "https://github.com/teamhanko/hanko/backend/config/config#/properties/email/properties/max_length")                           |
| [optional](#optional)                                  | `boolean` | Optional | cannot be null | [Config](hanko-properties-email-properties-optional "https://github.com/teamhanko/hanko/backend/config/config#/properties/email/properties/optional")                               |
| [passcode\_ttl](#passcode_ttl)                         | `integer` | Optional | cannot be null | [Config](hanko-properties-email-properties-passcode_ttl "https://github.com/teamhanko/hanko/backend/config/config#/properties/email/properties/passcode_ttl")                       |
| [require\_verification](#require_verification)         | `boolean` | Optional | cannot be null | [Config](hanko-properties-email-properties-require_verification "https://github.com/teamhanko/hanko/backend/config/config#/properties/email/properties/require_verification")       |
| [use\_as\_login\_identifier](#use_as_login_identifier) | `boolean` | Optional | cannot be null | [Config](hanko-properties-email-properties-use_as_login_identifier "https://github.com/teamhanko/hanko/backend/config/config#/properties/email/properties/use_as_login_identifier") |
| [use\_for\_authentication](#use_for_authentication)    | `boolean` | Optional | cannot be null | [Config](hanko-properties-email-properties-use_for_authentication "https://github.com/teamhanko/hanko/backend/config/config#/properties/email/properties/use_for_authentication")   |

## acquire\_on\_login

`acquire_on_login` determines whether users, provided that they do not already have registered an email,
are prompted to provide an email on login.

`acquire_on_login`

* is optional

* Type: `boolean`

* cannot be null

## acquire\_on\_registration

`acquire_on_registration` determines whether users are prompted to provide an email on registration.

`acquire_on_registration`

* is optional

* Type: `boolean`

* cannot be null

### acquire\_on\_registration Default Value

The default value is:

```json
true
```

## enabled

`enabled` determines whether emails are enabled.

`enabled`

* is optional

* Type: `boolean`

* cannot be null

### enabled Default Value

The default value is:

```json
true
```

## limit

'limit' determines the maximum number of emails a user can register.

`limit`

* is optional

* Type: `integer`

* cannot be null

### limit Default Value

The default value is:

```json
100
```

## max\_length

`max_length` specifies the maximum allowed length of an email address.

`max_length`

* is optional

* Type: `integer`

* cannot be null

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

* Type: `boolean`

* cannot be null

### optional Default Value

The default value is:

```json
true
```

## passcode\_ttl

`passcode_ttl` specifies, in seconds, how long a passcode is valid for.

`passcode_ttl`

* is optional

* Type: `integer`

* cannot be null

### passcode\_ttl Default Value

The default value is:

```json
300
```

## require\_verification

`require_verification` determines whether newly created emails must be verified by providing a passcode sent
to respective address.

`require_verification`

* is optional

* Type: `boolean`

* cannot be null

### require\_verification Default Value

The default value is:

```json
true
```

## use\_as\_login\_identifier

`use_as_login_identifier` determines whether emails can be used as an identifier on login.

`use_as_login_identifier`

* is optional

* Type: `boolean`

* cannot be null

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

* Type: `boolean`

* cannot be null

### use\_for\_authentication Default Value

The default value is:

```json
true
```
