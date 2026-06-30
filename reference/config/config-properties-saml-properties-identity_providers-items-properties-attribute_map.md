## Version

`v3.0.0`


## attribute\_map Type

`object` ([attribute\_map](config-properties-saml-properties-identity_providers-items-properties-attribute_map))

# attribute\_map Properties

| Property                                   | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                                                                                               |
| :----------------------------------------- | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [name](#name)                              | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-name "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/name")                             |
| [family\_name](#family_name)               | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-family_name "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/family_name")               |
| [given\_name](#given_name)                 | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-given_name "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/given_name")                 |
| [middle\_name](#middle_name)               | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-middle_name "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/middle_name")               |
| [nickname](#nickname)                      | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-nickname "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/nickname")                     |
| [preferred\_username](#preferred_username) | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-preferred_username "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/preferred_username") |
| [profile](#profile)                        | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-profile "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/profile")                       |
| [picture](#picture)                        | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-picture "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/picture")                       |
| [website](#website)                        | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-website "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/website")                       |
| [gender](#gender)                          | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-gender "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/gender")                         |
| [birthdate](#birthdate)                    | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-birthdate "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/birthdate")                   |
| [zone\_info](#zone_info)                   | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-zone_info "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/zone_info")                   |
| [locale](#locale)                          | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-locale "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/locale")                         |
| [updated\_at](#updated_at)                 | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-updated_at "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/updated_at")                 |
| [email](#email)                            | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-email "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/email")                           |
| [email\_verified](#email_verified)         | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-email_verified "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/email_verified")         |
| [phone](#phone)                            | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-phone "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/phone")                           |
| [phone\_verified](#phone_verified)         | `string` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map-properties-phone_verified "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map/properties/phone_verified")         |

## name



`name`

* is optional

* cannot be null

### name Type

`string`

### name Default Value

The default value is:

```json
"http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name"
```

## family\_name



`family_name`

* is optional

* cannot be null

### family\_name Type

`string`

### family\_name Default Value

The default value is:

```json
"http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname"
```

## given\_name



`given_name`

* is optional

* cannot be null

### given\_name Type

`string`

### given\_name Default Value

The default value is:

```json
"http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname"
```

## middle\_name



`middle_name`

* is optional

* cannot be null

### middle\_name Type

`string`

## nickname



`nickname`

* is optional

* cannot be null

### nickname Type

`string`

## preferred\_username



`preferred_username`

* is optional

* cannot be null

### preferred\_username Type

`string`

## profile



`profile`

* is optional

* cannot be null

### profile Type

`string`

## picture



`picture`

* is optional

* cannot be null

### picture Type

`string`

## website



`website`

* is optional

* cannot be null

### website Type

`string`

## gender



`gender`

* is optional

* cannot be null

### gender Type

`string`

## birthdate



`birthdate`

* is optional

* cannot be null

### birthdate Type

`string`

## zone\_info



`zone_info`

* is optional

* cannot be null

### zone\_info Type

`string`

## locale



`locale`

* is optional

* cannot be null

### locale Type

`string`

## updated\_at



`updated_at`

* is optional

* cannot be null

### updated\_at Type

`string`

## email



`email`

* is optional

* cannot be null

### email Type

`string`

### email Default Value

The default value is:

```json
"http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress"
```

## email\_verified



`email_verified`

* is optional

* cannot be null

### email\_verified Type

`string`

## phone



`phone`

* is optional

* cannot be null

### phone Type

`string`

## phone\_verified



`phone_verified`

* is optional

* cannot be null

### phone\_verified Type

`string`
