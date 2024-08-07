# username Properties

| Property                                               | Type      | Required | Nullable       | Defined by                                                                                                                                                                                   |
| :----------------------------------------------------- | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [acquire\_on\_login](#acquire_on_login)                | `boolean` | Optional | cannot be null | [Config](hanko-properties-username-properties-acquire_on_login "https://github.com/teamhanko/hanko/backend/config/config#/properties/username/properties/acquire_on_login")               |
| [acquire\_on\_registration](#acquire_on_registration)  | `boolean` | Optional | cannot be null | [Config](hanko-properties-username-properties-acquire_on_registration "https://github.com/teamhanko/hanko/backend/config/config#/properties/username/properties/acquire_on_registration") |
| [enabled](#enabled)                                    | `boolean` | Optional | cannot be null | [Config](hanko-properties-username-properties-enabled "https://github.com/teamhanko/hanko/backend/config/config#/properties/username/properties/enabled")                                 |
| [max\_length](#max_length)                             | `integer` | Optional | cannot be null | [Config](hanko-properties-username-properties-max_length "https://github.com/teamhanko/hanko/backend/config/config#/properties/username/properties/max_length")                           |
| [min\_length](#min_length)                             | `integer` | Optional | cannot be null | [Config](hanko-properties-username-properties-min_length "https://github.com/teamhanko/hanko/backend/config/config#/properties/username/properties/min_length")                           |
| [optional](#optional)                                  | `boolean` | Optional | cannot be null | [Config](hanko-properties-username-properties-optional "https://github.com/teamhanko/hanko/backend/config/config#/properties/username/properties/optional")                               |
| [use\_as\_login\_identifier](#use_as_login_identifier) | `boolean` | Optional | cannot be null | [Config](hanko-properties-username-properties-use_as_login_identifier "https://github.com/teamhanko/hanko/backend/config/config#/properties/username/properties/use_as_login_identifier") |

## acquire\_on\_login

`acquire_on_login` determines whether users, provided that they do not already have set a username,
are prompted to provide a username on login.

`acquire_on_login`

* is optional

* Type: `boolean`

* cannot be null

### acquire\_on\_login Default Value

The default value is:

```json
true
```

## acquire\_on\_registration

`acquire_on_registration` determines whether users are prompted to provide a username on registration.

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

`enabled` determines whether users can set a unique username.

Usernames can contain letters (a-z,A-Z), numbers (0-9), and underscores.

`enabled`

* is optional

* Type: `boolean`

* cannot be null

## max\_length

`max_length` specifies the maximum allowed length of a username.

`max_length`

* is optional

* Type: `integer`

* cannot be null

### max\_length Default Value

The default value is:

```json
32
```

## min\_length

`min_length` specifies the minimum length of a username.

`min_length`

* is optional

* Type: `integer`

* cannot be null

### min\_length Default Value

The default value is:

```json
3
```

## optional

`optional` determines whether users must provide a username when prompted. The username can only be changed but
not deleted if usernames are required (`optional: false`).

`optional`

* is optional

* Type: `boolean`

* cannot be null

### optional Default Value

The default value is:

```json
true
```

## use\_as\_login\_identifier

`use_as_login_identifier` determines whether usernames, if enabled, can be used for logging in.

`use_as_login_identifier`

* is optional

* Type: `boolean`

* cannot be null

### use\_as\_login\_identifier Default Value

The default value is:

```json
true
```
