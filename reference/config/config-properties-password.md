## Version

`v2.7.0`


## password Type

`object` ([password](config-properties-password))

# password Properties

| Property                                              | Type      | Required | Nullable       | Defined by                                                                                                                                                                                       |
| :---------------------------------------------------- | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [acquire\_on\_registration](#acquire_on_registration) | `string`  | Optional | cannot be null | [Config](config-properties-password-properties-acquire_on_registration "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/password/properties/acquire_on_registration") |
| [acquire\_on\_login](#acquire_on_login)               | `string`  | Optional | cannot be null | [Config](config-properties-password-properties-acquire_on_login "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/password/properties/acquire_on_login")               |
| [enabled](#enabled)                                   | `boolean` | Optional | cannot be null | [Config](config-properties-password-properties-enabled "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/password/properties/enabled")                                 |
| [min\_length](#min_length)                            | `integer` | Optional | cannot be null | [Config](config-properties-password-properties-min_length "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/password/properties/min_length")                           |
| [min\_password\_length](#min_password_length)         | `integer` | Optional | cannot be null | [Config](config-properties-password-properties-min_password_length "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/password/properties/min_password_length")         |
| [optional](#optional)                                 | `boolean` | Optional | cannot be null | [Config](config-properties-password-properties-optional "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/password/properties/optional")                               |
| [recovery](#recovery)                                 | `boolean` | Optional | cannot be null | [Config](config-properties-password-properties-recovery "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/password/properties/recovery")                               |

## acquire\_on\_registration

`acquire_on_registration` configures how users are prompted creating a password on registration.

`acquire_on_registration`

* is optional

* cannot be null

### acquire\_on\_registration Type

`string`

### acquire\_on\_registration Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value           | Explanation                                                                                                                                                                                                                                                                                  |
| :-------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"always"`      | Indicates that users are always prompted to create a password on registration.                                                                                                                                                                                                               |
| `"conditional"` | Indicates that users are prompted to create a password on registration as long as the user does&#xA;						not have a passkey.&#xA;&#xA;						If passkeys are also conditionally acquired on registration, then users are given a choice as&#xA;						to what type of credential to register. |
| `"never"`       | Indicates that users are never prompted to create a password on registration.                                                                                                                                                                                                                |

### acquire\_on\_registration Default Value

The default value is:

```json
"always"
```

## acquire\_on\_login

`acquire_on_login` configures how users are prompted creating a password on login.

`acquire_on_login`

* is optional

* cannot be null

### acquire\_on\_login Type

`string`

### acquire\_on\_login Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value           | Explanation                                                                                                                                                                                                                                                                                                   |
| :-------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"always"`      | Indicates that users are always prompted to create a password on login&#xA;					provided that they do not already have a password.                                                                                                                                                                            |
| `"conditional"` | Indicates that users are prompted to create a password on login provided that&#xA;						they do not already have a password and do not have a passkey.&#xA;&#xA;						If passkeys are also conditionally acquired on login then users are given a choice as to what&#xA;						type of credential to register. |
| `"never"`       | Indicates that users are never prompted to create a password on login.                                                                                                                                                                                                                                        |

### acquire\_on\_login Default Value

The default value is:

```json
"never"
```

## enabled

`enabled` determines whether passwords are enabled or disabled.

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

## min\_length

`min_length` determines the minimum password length.

`min_length`

* is optional

* cannot be null

### min\_length Type

`integer`

### min\_length Default Value

The default value is:

```json
8
```

## min\_password\_length

Deprecated. Use `min_length` instead.

`min_password_length`

* is optional

* cannot be null

### min\_password\_length Type

`integer`

### min\_password\_length Default Value

The default value is:

```json
8
```

## optional

`optional` determines whether users must set a password when prompted. The password cannot be deleted if
passwords are required (`optional: false`).

It also takes part in determining the order of password and passkey acquisition
on login and registration (see also `acquire_on_login` and `acquire_on_registration`): if one credential type is
required (`optional: false`) then that one takes precedence, i.e. is acquired first.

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

## recovery

`recovery` determines whether users can start a recovery process, e.g. in case of a forgotten password.

`recovery`

* is optional

* cannot be null

### recovery Type

`boolean`

### recovery Default Value

The default value is:

```json
true
```
