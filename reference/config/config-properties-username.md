## Version

`v3.1.1`


## username Type

`object` ([username](config-properties-username))

# username Properties

| Property                                            | Type      | Required | Nullable       | Defined by                                                                                                                                                                                       |
| :-------------------------------------------------- | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [acquire_on_login](#acquire_on_login)               | `boolean` | Required | cannot be null | [Config](config-properties-username-properties-acquire_on_login "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/username/properties/acquire_on_login")               |
| [acquire_on_registration](#acquire_on_registration) | `boolean` | Required | cannot be null | [Config](config-properties-username-properties-acquire_on_registration "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/username/properties/acquire_on_registration") |
| [enabled](#enabled)                                 | `boolean` | Required | cannot be null | [Config](config-properties-username-properties-enabled "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/username/properties/enabled")                                 |
| [max_length](#max_length)                           | `integer` | Required | cannot be null | [Config](config-properties-username-properties-max_length "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/username/properties/max_length")                           |
| [min_length](#min_length)                           | `integer` | Required | cannot be null | [Config](config-properties-username-properties-min_length "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/username/properties/min_length")                           |
| [optional](#optional)                               | `boolean` | Required | cannot be null | [Config](config-properties-username-properties-optional "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/username/properties/optional")                               |
| [use_as_login_identifier](#use_as_login_identifier) | `boolean` | Required | cannot be null | [Config](config-properties-username-properties-use_as_login_identifier "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/username/properties/use_as_login_identifier") |

## acquire_on_login

`acquire_on_login` determines whether users, provided that they do not already have set a username,
are prompted to provide a username on login.

`acquire_on_login`

* is required

* cannot be null

### acquire_on_login Type

`boolean`

### acquire_on_login Default Value

The default value is:

```json
true
```

## acquire_on_registration

`acquire_on_registration` determines whether users are prompted to provide a username on registration.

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

`enabled` determines whether users can set a unique username.

Usernames can contain letters (a-z,A-Z), numbers (0-9), and underscores.

`enabled`

* is required

* cannot be null

### enabled Type

`boolean`

### enabled Default Value

The default value is:

```json
false
```

## max_length

`max_length` specifies the maximum allowed length of a username.

`max_length`

* is required

* cannot be null

### max_length Type

`integer`

### max_length Default Value

The default value is:

```json
32
```

## min_length

`min_length` specifies the minimum length of a username.

`min_length`

* is required

* cannot be null

### min_length Type

`integer`

### min_length Default Value

The default value is:

```json
3
```

## optional

`optional` determines whether users must provide a username when prompted. The username can only be changed but
not deleted if usernames are required (`optional: false`).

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

## use_as_login_identifier

`use_as_login_identifier` determines whether usernames, if enabled, can be used for logging in.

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
