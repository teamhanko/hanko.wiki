## Version

`v3.2.0`


## retention Type

`string`

## retention Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value          | Explanation                                                                                                                                           |    |    |
| :------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------- | :- | :- |
| `"session"`    | Issues a temporary cookie that lasts for the duration of the browser session.                                                                         |
| `"persistent"` | Issues a cookie that remains stored on the user's device until it reaches its expiration date.                                                        |
| `"prompt"`     | Allows the user to choose whether to stay signed in. If the user selects 'Stay signed in', a persistent cookie is issued; a session cookie otherwise. |

## retention Default Value

The default value is:

```json
"persistent"
```
