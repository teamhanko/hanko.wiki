## Version

`v3.0.3`


## items Type

`object` ([ImportEntry](user_import-importentry))

# items Properties

| Property                                       | Type     | Required | Nullable       | Defined by                                                                                                                                                                                      |
| :--------------------------------------------- | :------- | :------- | :------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [user\_id](#user_id)                           | `string` | Optional | cannot be null | [User import](user_import-importentry-properties-user_id "https://github.com/teamhanko/hanko/backend/v3/cmd/user/import-or-export-list#/items/properties/user_id")                           |
| [emails](#emails)                              | `array`  | Required | cannot be null | [User import](user_import-importentry-properties-emails "https://github.com/teamhanko/hanko/backend/v3/cmd/user/import-or-export-list#/items/properties/emails")                             |
| [username](#username)                          | `string` | Optional | cannot be null | [User import](user_import-importentry-properties-username "https://github.com/teamhanko/hanko/backend/v3/cmd/user/import-or-export-list#/items/properties/username")                         |
| [webauthn\_credentials](#webauthn_credentials) | `array`  | Optional | cannot be null | [User import](user_import-importentry-properties-webauthn_credentials "https://github.com/teamhanko/hanko/backend/v3/cmd/user/import-or-export-list#/items/properties/webauthn_credentials") |
| [password](#password)                          | `object` | Optional | cannot be null | [User import](user_import-importentry-properties-password "https://github.com/teamhanko/hanko/backend/v3/cmd/user/import-or-export-list#/items/properties/password")                         |
| [otp\_secret](#otp_secret)                     | `object` | Optional | cannot be null | [User import](user_import-importentry-properties-otp_secret "https://github.com/teamhanko/hanko/backend/v3/cmd/user/import-or-export-list#/items/properties/otp_secret")                     |
| [created\_at](#created_at)                     | `string` | Optional | cannot be null | [User import](user_import-importentry-properties-created_at "https://github.com/teamhanko/hanko/backend/v3/cmd/user/import-or-export-list#/items/properties/created_at")                     |
| [updated\_at](#updated_at)                     | `string` | Optional | cannot be null | [User import](user_import-importentry-properties-updated_at "https://github.com/teamhanko/hanko/backend/v3/cmd/user/import-or-export-list#/items/properties/updated_at")                     |

## user\_id

UserID optional uuid.v4. If not provided a new one will be generated for the user

`user_id`

* is optional

* cannot be null

### user\_id Type

`string`

## emails

Emails optional list of emails

`emails`

* is required

* cannot be null

### emails Type

`object[]` ([ImportEmail](user_import-importentry-properties-emails-importemail))

### emails Constraints

**minimum number of items**: the minimum number of items for this array is: `1`

## username

Username optional username of the user

`username`

* is optional

* cannot be null

### username Type

`string`

## webauthn\_credentials

WebauthnCredentials optional list of WebAuthn credentials of a user. Includes passkeys and MFA credentials.

`webauthn_credentials`

* is optional

* cannot be null

### webauthn\_credentials Type

`object[]` ([Details](user_import-importentry-properties-webauthn_credentials-items))

## password

Password optional password.

`password`

* is optional

* cannot be null

### password Type

`object` ([Details](user_import-importentry-properties-password))

## otp\_secret

OTPSecret optional TOTP secret for MFA.

`otp_secret`

* is optional

* cannot be null

### otp\_secret Type

`object` ([Details](user_import-importentry-properties-otp_secret))

## created\_at

CreatedAt optional timestamp of the users' creation. Will be set to the import date if not provided.

`created_at`

* is optional

* cannot be null

* format: date-time

### created\_at Type

`string`

### created\_at Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")

## updated\_at

UpdatedAt optional timestamp of the last update to the user. Will be set to the import date if not provided.

`updated_at`

* is optional

* cannot be null

* format: date-time

### updated\_at Type

`string`

### updated\_at Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")
