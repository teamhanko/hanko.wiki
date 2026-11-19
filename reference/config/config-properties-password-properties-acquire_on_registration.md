## Version

`v3.2.0`


## acquire_on_registration Type

`string`

## acquire_on_registration Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value           | Explanation                                                                                                                                                                                                                                                                                  |    |    |
| :-------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :- | :- |
| `"always"`      | Indicates that users are always prompted to create a password on registration.                                                                                                                                                                                                               |
| `"conditional"` | Indicates that users are prompted to create a password on registration as long as the user does&#xA;						not have a passkey.&#xA;&#xA;						If passkeys are also conditionally acquired on registration, then users are given a choice as&#xA;						to what type of credential to register. |
| `"never"`       | Indicates that users are never prompted to create a password on registration.                                                                                                                                                                                                                |

## acquire_on_registration Default Value

The default value is:

```json
"always"
```
