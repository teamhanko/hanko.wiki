## Version

`v3.1.2`


## items Type

`object` ([Details](config-properties-saml-properties-identity_providers-items))

# items Properties

| Property                                            | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                                                       |
| :-------------------------------------------------- | :-------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [enabled](#enabled)                                 | `boolean` | Required | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-enabled "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/enabled")                                 |
| [name](#name)                                       | `string`  | Required | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-name "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/name")                                       |
| [domain](#domain)                                   | `string`  | Required | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-domain "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/domain")                                   |
| [metadata_url](#metadata_url)                       | `string`  | Required | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-metadata_url "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/metadata_url")                       |
| [skip_email_verification](#skip_email_verification) | `boolean` | Required | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-skip_email_verification "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/skip_email_verification") |
| [attribute_map](#attribute_map)                     | `object`  | Required | cannot be null | [Config](config-properties-saml-properties-identity_providers-items-properties-attribute_map "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers/items/properties/attribute_map")                     |

## enabled

`enabled` activates or deactivates the identity provider.

`enabled`

* is required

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

* is required

* cannot be null

### name Type

`string`

## domain

At login the domain will be extracted from the users email address and then used to identify the idp to use.
This tag defines for which domain the idp is used.

`domain`

* is required

* cannot be null

### domain Type

`string`

## metadata_url

`metadata_url` is the URL the API can retrieve IdP metadata from.

`metadata_url`

* is required

* cannot be null

### metadata_url Type

`string`

## skip_email_verification

`skip_email_verification` determines whether the check if the `email_verified` attribute in the IdP response
will be skipped.

`skip_email_verification`

* is required

* cannot be null

### skip_email_verification Type

`boolean`

## attribute_map

`attribute_map` is a map of attributes used to map attributes in IdP response to custom attributes at
Hanko.

`attribute_map`

* is required

* cannot be null

### attribute_map Type

`object` ([attribute_map](config-properties-saml-properties-identity_providers-items-properties-attribute_map))
