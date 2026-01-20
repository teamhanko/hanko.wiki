## Version

`v2.4.0`


## password Type

`object` ([Details](user_import-importentry-properties-password))

# password Properties

| Property                   | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                          |
| :------------------------- | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [password](#password)      | `string` | Required | cannot be null | [User import](user_import-importentry-properties-password-properties-password "https://github.com/teamhanko/hanko/backend/v2/cmd/user/import-or-export-list#/items/properties/password/properties/password")     |
| [created\_at](#created_at) | `string` | Optional | cannot be null | [User import](user_import-importentry-properties-password-properties-created_at "https://github.com/teamhanko/hanko/backend/v2/cmd/user/import-or-export-list#/items/properties/password/properties/created_at") |
| [updated\_at](#updated_at) | `string` | Optional | cannot be null | [User import](user_import-importentry-properties-password-properties-updated_at "https://github.com/teamhanko/hanko/backend/v2/cmd/user/import-or-export-list#/items/properties/password/properties/updated_at") |

## password

Password hash of the password in bcrypt format.

`password`

* is required

* cannot be null

### password Type

`string`

## created\_at

CreatedAt optional timestamp when the password was created. Will be set to the import date if not provided.

`created_at`

* is optional

* cannot be null

* format: date-time

### created\_at Type

`string`

### created\_at Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")

## updated\_at

UpdatedAt optional timestamp of the last update to the password. Will be set to the import date if not provided.

`updated_at`

* is optional

* cannot be null

* format: date-time

### updated\_at Type

`string`

### updated\_at Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")
