## Version

`v3.2.1`


## password Type

`object` ([password](config-properties-password))

# password Properties

| Property                                            | Type      | Required | Nullable       | Defined by                                                                                                                                                                                       |
| :-------------------------------------------------- | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [acquire_on_registration](#acquire_on_registration) | `string`  | Required | cannot be null | [Config](config-properties-password-properties-acquire_on_registration "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/password/properties/acquire_on_registration") |
| [acquire_on_login](#acquire_on_login)               | `string`  | Required | cannot be null | [Config](config-properties-password-properties-acquire_on_login "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/password/properties/acquire_on_login")               |
| [enabled](#enabled)                                 | `boolean` | Required | cannot be null | [Config](config-properties-password-properties-enabled "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/password/properties/enabled")                                 |
| [min_length](#min_length)                           | `integer` | Required | cannot be null | [Config](config-properties-password-properties-min_length "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/password/properties/min_length")                           |
| [optional](#optional)                               | `boolean` | Required | cannot be null | [Config](config-properties-password-properties-optional "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/password/properties/optional")                               |
| [recovery](#recovery)                               | `boolean` | Required | cannot be null | [Config](config-properties-password-properties-recovery "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/password/properties/recovery")                               |

## acquire_on_registration

`acquire_on_registration` configures how users are prompted creating a password on registration.

`acquire_on_registration`

* is required

* cannot be null

### acquire_on_registration Type

`string`

### acquire_on_registration Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value           | Explanation                                                                                                                                                                                                                                                                                  |    |    |
| :-------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :- | :- |
| `"always"`      | Indicates that users are always prompted to create a password on registration.                                                                                                                                                                                                               |
| `"conditional"` | Indicates that users are prompted to create a password on registration as long as the user does&#xA;						not have a passkey.&#xA;&#xA;						If passkeys are also conditionally acquired on registration, then users are given a choice as&#xA;						to what type of credential to register. |
| `"never"`       | Indicates that users are never prompted to create a password on registration.                                                                                                                                                                                                                |

### acquire_on_registration Default Value

The default value is:

```json
"always"
```

## acquire_on_login

`acquire_on_login` configures how users are prompted creating a password on login.

`acquire_on_login`

* is required

* cannot be null

### acquire_on_login Type

`string`

### acquire_on_login Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value           | Explanation                                                                                                                                                                                                                                                                                                   |    |    |
| :-------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :- | :- |
| `"always"`      | Indicates that users are always prompted to create a password on login&#xA;					provided that they do not already have a password.                                                                                                                                                                            |
| `"conditional"` | Indicates that users are prompted to create a password on login provided that&#xA;						they do not already have a password and do not have a passkey.&#xA;&#xA;						If passkeys are also conditionally acquired on login then users are given a choice as to what&#xA;						type of credential to register. |
| `"never"`       | Indicates that users are never prompted to create a password on login.                                                                                                                                                                                                                                        |

### acquire_on_login Default Value

The default value is:

```json
"never"
```

## enabled

`enabled` determines whether passwords are enabled or disabled.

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

## min_length

`min_length` determines the minimum password length.

`min_length`

* is required

* cannot be null

### min_length Type

`integer`

### min_length Default Value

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

* is required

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

* is required

* cannot be null

### recovery Type

`boolean`

### recovery Default Value

The default value is:

```json
true
```
