## Version

`v2.3.0`


## items Type

`object` ([ImportEmail](user_import-importentry-properties-emails-importemail))

# items Properties

| Property                     | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                          |
| :--------------------------- | :-------- | :------- | :------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [address](#address)          | `string`  | Required | cannot be null | [User import](user_import-importentry-properties-emails-importemail-properties-address "https://github.com/teamhanko/hanko/backend/v2/cmd/user/import-or-export-list#/items/properties/emails/items/properties/address")         |
| [is\_primary](#is_primary)   | `boolean` | Required | cannot be null | [User import](user_import-importentry-properties-emails-importemail-properties-is_primary "https://github.com/teamhanko/hanko/backend/v2/cmd/user/import-or-export-list#/items/properties/emails/items/properties/is_primary")   |
| [is\_verified](#is_verified) | `boolean` | Required | cannot be null | [User import](user_import-importentry-properties-emails-importemail-properties-is_verified "https://github.com/teamhanko/hanko/backend/v2/cmd/user/import-or-export-list#/items/properties/emails/items/properties/is_verified") |

## address

Address Valid email address

`address`

* is required

* cannot be null

* format: email

### address Type

`string`

### address Constraints

**email**: the string must be an email address, according to [RFC 5322, section 3.4.1](https://tools.ietf.org/html/rfc5322 "check the specification")

## is\_primary

IsPrimary indicates if this is the primary email of the users. In the Emails array there has to be exactly one primary email.

`is_primary`

* is required

* cannot be null

### is\_primary Type

`boolean`

## is\_verified

IsVerified indicates if the email address was previously verified.

`is_verified`

* is required

* cannot be null

### is\_verified Type

`boolean`
