## Version

`v1.3.3-beta`


## user\_verification Type

`string`

## user\_verification Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value           | Explanation                                                                                                                    |
| :-------------- | :----------------------------------------------------------------------------------------------------------------------------- |
| `"required"`    | Indicates that user verification is always required.                                                                           |
| `"preferred"`   | Indicates that user verification is preferred but will not fail the operation if no&#xA;						user verification was performed. |
| `"discouraged"` | Indicates that no user verification should be performed.                                                                       |

## user\_verification Default Value

The default value is:

```json
"preferred"
```
