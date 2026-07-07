## Version

`v3.0.4`


## otp\_secret Type

`object` ([Details](user_import-importentry-properties-otp_secret))

# otp\_secret Properties

| Property                   | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                              |
| :------------------------- | :------- | :------- | :------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [secret](#secret)          | `string` | Required | cannot be null | [User import](user_import-importentry-properties-otp_secret-properties-secret "https://github.com/teamhanko/hanko/backend/v3/cmd/user/import-or-export-list#/items/properties/otp_secret/properties/secret")         |
| [created\_at](#created_at) | `string` | Optional | cannot be null | [User import](user_import-importentry-properties-otp_secret-properties-created_at "https://github.com/teamhanko/hanko/backend/v3/cmd/user/import-or-export-list#/items/properties/otp_secret/properties/created_at") |
| [updated\_at](#updated_at) | `string` | Optional | cannot be null | [User import](user_import-importentry-properties-otp_secret-properties-updated_at "https://github.com/teamhanko/hanko/backend/v3/cmd/user/import-or-export-list#/items/properties/otp_secret/properties/updated_at") |

## secret

Secret of the TOTP credential. TOTP credential must be generated for a period of 30 seconds and SHA1 hash algorithm.

`secret`

* is required

* cannot be null

### secret Type

`string`

## created\_at

CreatedAt optional timestamp when the otp secret was created. Will be set to the import date if not provided.

`created_at`

* is optional

* cannot be null

* format: date-time

### created\_at Type

`string`

### created\_at Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")

## updated\_at

UpdatedAt optional timestamp of the last update to the otp secret. Will be set to the import date if not provided.

`updated_at`

* is optional

* cannot be null

* format: date-time

### updated\_at Type

`string`

### updated\_at Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")
