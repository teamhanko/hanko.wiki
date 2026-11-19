## Version

`v3.2.0`


## user_verification Type

`string`

## user_verification Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value           | Explanation                                                                                                                    |    |    |
| :-------------- | :----------------------------------------------------------------------------------------------------------------------------- | :- | :- |
| `"required"`    | Indicates that user verification is always required.                                                                           |
| `"preferred"`   | Indicates that user verification is preferred but will not fail the operation if no&#xA;						user verification was performed. |
| `"discouraged"` | Indicates that no user verification should be performed.                                                                       |

## user_verification Default Value

The default value is:

```json
"preferred"
```
