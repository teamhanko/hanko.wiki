## Version

`v3.2.0`


## items Type

`string` ([events](config-properties-webhooks-properties-hooks-hooks-properties-events-events))

## items Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value                              | Explanation                                                                                                                                                                |    |    |
| :--------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :- | :- |
| `"user"`                           | Triggers on: user creation, user deletion, user update, email creation, email deletion, change of primary email                                                            |
| `"user.create"`                    | Triggers on: user creation                                                                                                                                                 |
| `"user.delete"`                    | Triggers on: user deletion                                                                                                                                                 |
| `"user.login"`                     | Triggers on: user login                                                                                                                                                    |
| `"user.update"`                    | Triggers on: user update, email creation, email deletion, change of primary email, change of a custom claim                                                                |
| `"user.update.custom_claims"`      | Triggers on: change of a custom claim                                                                                                                                      |
| `"user.update.email"`              | Triggers on: email creation, email deletion, change of primary email                                                                                                       |
| `"user.update.email.create"`       | Triggers on: email creation                                                                                                                                                |
| `"user.update.email.delete"`       | Triggers on: email deletion                                                                                                                                                |
| `"user.update.email.primary"`      | Triggers on: change of primary email                                                                                                                                       |
| `"user.update.password.update"`    | Triggers on: change of password                                                                                                                                            |
| `"user.update.username"`           | Triggers on: username creation, username deletion, change of username                                                                                                      |
| `"user.update.username.create"`    | Triggers on: username creation                                                                                                                                             |
| `"user.update.username.delete"`    | Triggers on: username deletion                                                                                                                                             |
| `"user.update.username.update"`    | Triggers on: change of username                                                                                                                                            |
| `"email.send"`                     | Triggers on: an email was sent or should be sent                                                                                                                           |
| `"session"`                        | Triggers on: session creation via a flow or the admin API, session deletion via logout, self-service revocation, admin revocation, idle timeout, or session limit eviction |
| `"session.create"`                 | Triggers on: session creation via a flow or the admin API                                                                                                                  |
| `"session.create.flow"`            | Triggers on: session creation via the login, registration, third-party, or token exchange flow                                                                             |
| `"session.create.admin"`           | Triggers on: session creation via the admin API                                                                                                                            |
| `"session.delete"`                 | Triggers on: session deletion via logout, self-service revocation, admin revocation, idle timeout, or session limit eviction                                               |
| `"session.delete.explicit"`        | Triggers on: session deletion initiated by the session owner                                                                                                               |
| `"session.delete.explicit.logout"` | Triggers on: session deletion via logout                                                                                                                                   |
| `"session.delete.explicit.revoke"` | Triggers on: session deletion via the session owner revoking one of their own sessions                                                                                     |
| `"session.delete.admin"`           | Triggers on: session deletion initiated by an admin                                                                                                                        |
| `"session.delete.admin.revoke"`    | Triggers on: session deletion via the admin API                                                                                                                            |
| `"session.delete.passive"`         | Triggers on: automatic session deletion not initiated by a user or admin                                                                                                   |
| `"session.delete.passive.expire"`  | Triggers on: session deletion due to idle timeout                                                                                                                          |
| `"session.delete.passive.limit"`   | Triggers on: session deletion due to exceeding the session limit                                                                                                           |
