## Version

`v3.2.0`


## acquire_on_login Type

`string`

## acquire_on_login Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value           | Explanation                                                                                                                                                                                                                                                                                                   |    |    |
| :-------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :- | :- |
| `"always"`      | Indicates that users are always prompted to create a password on login&#xA;					provided that they do not already have a password.                                                                                                                                                                            |
| `"conditional"` | Indicates that users are prompted to create a password on login provided that&#xA;						they do not already have a password and do not have a passkey.&#xA;&#xA;						If passkeys are also conditionally acquired on login then users are given a choice as to what&#xA;						type of credential to register. |
| `"never"`       | Indicates that users are never prompted to create a password on login.                                                                                                                                                                                                                                        |

## acquire_on_login Default Value

The default value is:

```json
"never"
```
