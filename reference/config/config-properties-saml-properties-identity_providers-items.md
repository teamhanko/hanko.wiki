## Version

`v2.2.0`


## items Type

`object` ([Details](config-properties-saml-properties-identity_providers-items))

# items Properties

| Property                                              | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                                                       |
| :---------------------------------------------------- | :-------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [enabled](#enabled)                                   | `boolean` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-enabled "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/saml/properties/identity_providers/items/properties/enabled")                                 |
| [name](#name)                                         | `string`  | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-name "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/saml/properties/identity_providers/items/properties/name")                                       |
| [domain](#domain)                                     | `string`  | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-domain "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/saml/properties/identity_providers/items/properties/domain")                                   |
| [metadata\_url](#metadata_url)                        | `string`  | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-metadata_url "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/saml/properties/identity_providers/items/properties/metadata_url")                       |
| [skip\_email\_verification](#skip_email_verification) | `boolean` | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-skip_email_verification "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/saml/properties/identity_providers/items/properties/skip_email_verification") |
| [attribute\_map](#attribute_map)                      | `object`  | Optional | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map")                     |

## enabled

`enabled` activates or deactivates the identity provider.

`enabled`

* is optional

* cannot be null

### enabled Type

`boolean`

### enabled Default Value

The default value is:

```json
false
```

## name

`name` is the name given for the identity provider.

`name`

* is optional

* cannot be null

### name Type

`string`

## domain

At login the domain will be extracted from the users email address and then used to identify the idp to use.
This tag defines for which domain the idp is used.

`domain`

* is optional

* cannot be null

### domain Type

`string`

## metadata\_url

`metadata_url` is the URL the API can retrieve IdP metadata from.

`metadata_url`

* is optional

* cannot be null

### metadata\_url Type

`string`

## skip\_email\_verification

`skip_email_verification` determines whether the check if the `email_verified` attribute in the IdP response
will be skipped.

`skip_email_verification`

* is optional

* cannot be null

### skip\_email\_verification Type

`boolean`

## attribute\_map

`attribute_map` is a map of attributes used to map attributes in IdP response to custom attributes at
Hanko.

`attribute_map`

* is optional

* cannot be null

### attribute\_map Type

`object` ([attribute\_map](config-properties-saml-properties-identity_providers-items-properties-attribute_map))
