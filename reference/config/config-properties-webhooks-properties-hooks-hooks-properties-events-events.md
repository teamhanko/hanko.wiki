## Version

`v2.2.0`


## items Type

`string` ([events](config-properties-webhooks-properties-hooks-hooks-properties-events-events))

## items Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value                           | Explanation                                                                                                     |
| :------------------------------ | :-------------------------------------------------------------------------------------------------------------- |
| `"user"`                        | Triggers on: user creation, user deletion, user update, email creation, email deletion, change of primary email |
| `"user.create"`                 | Triggers on: user creation                                                                                      |
| `"user.delete"`                 | Triggers on: user deletion                                                                                      |
| `"user.login"`                  | Triggers on: user login                                                                                         |
| `"user.update"`                 | Triggers on: user update, email creation, email deletion, change of primary email                               |
| `"user.update.email"`           | Triggers on: email creation, email deletion, change of primary email                                            |
| `"user.update.email.create"`    | Triggers on: email creation                                                                                     |
| `"user.update.email.delete"`    | Triggers on: email deletion                                                                                     |
| `"user.update.email.primary"`   | Triggers on: change of primary email                                                                            |
| `"user.update.password.update"` | Triggers on: change of password                                                                                 |
| `"user.update.username"`        | Triggers on: username creation, username deletion, change of username                                           |
| `"user.update.username.create"` | Triggers on: username creation                                                                                  |
| `"user.update.username.delete"` | Triggers on: username deletion                                                                                  |
| `"user.update.username.update"` | Triggers on: change of username                                                                                 |
| `"email.send"`                  | Triggers on: an email was sent or should be sent                                                                |
