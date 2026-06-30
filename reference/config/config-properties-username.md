## Version

`v3.0.0`


## username Type

`object` ([username](config-properties-username))

# username Properties

| Property                                               | Type      | Required | Nullable       | Defined by                                                                                                                                                                                       |
| :----------------------------------------------------- | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [acquire\_on\_login](#acquire_on_login)                | `boolean` | Required | cannot be null | [Config](config-properties-username-properties-acquire_on_login "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/username/properties/acquire_on_login")               |
| [acquire\_on\_registration](#acquire_on_registration)  | `boolean` | Required | cannot be null | [Config](config-properties-username-properties-acquire_on_registration "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/username/properties/acquire_on_registration") |
| [enabled](#enabled)                                    | `boolean` | Required | cannot be null | [Config](config-properties-username-properties-enabled "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/username/properties/enabled")                                 |
| [max\_length](#max_length)                             | `integer` | Required | cannot be null | [Config](config-properties-username-properties-max_length "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/username/properties/max_length")                           |
| [min\_length](#min_length)                             | `integer` | Required | cannot be null | [Config](config-properties-username-properties-min_length "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/username/properties/min_length")                           |
| [optional](#optional)                                  | `boolean` | Required | cannot be null | [Config](config-properties-username-properties-optional "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/username/properties/optional")                               |
| [use\_as\_login\_identifier](#use_as_login_identifier) | `boolean` | Required | cannot be null | [Config](config-properties-username-properties-use_as_login_identifier "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/username/properties/use_as_login_identifier") |

## acquire\_on\_login

`acquire_on_login` determines whether users, provided that they do not already have set a username,
are prompted to provide a username on login.

`acquire_on_login`

* is required

* cannot be null

### acquire\_on\_login Type

`boolean`

### acquire\_on\_login Default Value

The default value is:

```json
true
```

## acquire\_on\_registration

`acquire_on_registration` determines whether users are prompted to provide a username on registration.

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

## max\_length

`max_length` specifies the maximum allowed length of a username.

`max_length`

* is required

* cannot be null

### max\_length Type

`integer`

### max\_length Default Value

The default value is:

```json
32
```

## min\_length

`min_length` specifies the minimum length of a username.

`min_length`

* is required

* cannot be null

### min\_length Type

`integer`

### min\_length Default Value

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

## use\_as\_login\_identifier

`use_as_login_identifier` determines whether usernames, if enabled, can be used for logging in.

`use_as_login_identifier`

* is required

* cannot be null

### use\_as\_login\_identifier Type

`boolean`

### use\_as\_login\_identifier Default Value

The default value is:

```json
true
```
