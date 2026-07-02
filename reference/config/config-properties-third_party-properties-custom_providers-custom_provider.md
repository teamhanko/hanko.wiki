## Version

`v3.0.2`


## additionalProperties Type

`object` ([custom\_provider](config-properties-third_party-properties-custom_providers-custom_provider))

# additionalProperties Properties

| Property                                           | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                                                                                        |
| :------------------------------------------------- | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [acr\_values](#acr_values)                         | `array`   | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-acr_values "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/acr_values")                         |
| [allow\_linking](#allow_linking)                   | `boolean` | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-allow_linking "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/allow_linking")                   |
| [attribute\_mapping](#attribute_mapping)           | `object`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-attribute_mapping "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/attribute_mapping")           |
| [authorization\_endpoint](#authorization_endpoint) | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-authorization_endpoint "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/authorization_endpoint") |
| [issuer](#issuer)                                  | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-issuer "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/issuer")                                 |
| [client\_id](#client_id)                           | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-client_id "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/client_id")                           |
| [display\_name](#display_name)                     | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-display_name "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/display_name")                     |
| [enabled](#enabled)                                | `boolean` | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-enabled "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/enabled")                               |
| [prompt](#prompt)                                  | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-prompt "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/prompt")                                 |
| [scopes](#scopes)                                  | `array`   | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-scopes "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/scopes")                                 |
| [secret](#secret)                                  | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-secret "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/secret")                                 |
| [token\_endpoint](#token_endpoint)                 | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-token_endpoint "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/token_endpoint")                 |
| [use\_discovery](#use_discovery)                   | `boolean` | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-use_discovery "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/use_discovery")                   |
| [userinfo\_endpoint](#userinfo_endpoint)           | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-userinfo_endpoint "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/userinfo_endpoint")           |

## acr\_values

`acr_values` is a list of strings that specifies the Authentication Context Class Reference values that the
Authorization Server is being requested to use for processing this Authentication Request.

`acr_values`

* is required

* cannot be null

### acr\_values Type

`string[]`

## allow\_linking

`allow_linking` indicates whether existing accounts can be automatically linked with this provider.

Linking is based on matching one of the email addresses of an existing user account with the (primary)
email address of the third party provider account.

`allow_linking`

* is required

* cannot be null

### allow\_linking Type

`boolean`

### allow\_linking Default Value

The default value is:

```json
false
```

## attribute\_mapping

`attribute_mapping` defines a map that associates a set of known standard OIDC conformant end-user claims
(the key of a map entry) at the Hanko backend to claims retrieved from a third party provider (the value of the
map entry). This is primarily necessary if a non-OIDC provider is configured/used in which case it is probable
that user data returned from the userinfo endpoint does not already conform to OIDC standard claims.

Example: You configure an OAuth Provider (i.e. non-OIDC) and the provider's configured userinfo endpoint returns
an end-user's user ID at the provider not under a `sub` key in its JSON response but rather under a `user_id`
key. You would then configure an attribute mapping as follows:

```yaml
attribute_mapping:
 sub: user_id
```

See <https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims> for a list of known standard claims
that provider claims can be mapped into. Any other claims received from a provider are not discarded but are
retained internally in a `custom_claims` claim.

Mappings are one-to-one mappings, complex mappings (e.g. mapping concatenations of two claims) are not possible.

`attribute_mapping`

* is required

* cannot be null

### attribute\_mapping Type

`object` ([Details](config-properties-third_party-properties-custom_providers-custom_provider-properties-attribute_mapping))

## authorization\_endpoint

URL of the provider's authorization endpoint where the end-user is redirected to authenticate and grant consent for
an application to access their resources.

Required if `use_discovery` is false or omitted.

`authorization_endpoint`

* is required

* cannot be null

### authorization\_endpoint Type

`string`

## issuer

`issuer` is the provider's issuer identifier. It should be a URL that uses the "https"
scheme and has no query or fragment components.

Required if `use_discovery` is true.

`issuer`

* is required

* cannot be null

### issuer Type

`string`

## client\_id

`client_id` is the ID of the OAuth/OIDC client. Must be obtained from the provider.

Required if the provider is `enabled`.

`client_id`

* is required

* cannot be null

### client\_id Type

`string`

## display\_name

`display_name` is the name of the provider that is intended to be shown to an end-user.

Required if the provider is `enabled`.

`display_name`

* is required

* cannot be null

### display\_name Type

`string`

## enabled

`enabled` indicates if the provider is enabled or disabled.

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

## prompt

`prompt` specifies whether the Authorization Server prompts the End-User for reauthentication and consent.
Possible values are:

* login
* none
* consent
* select\_account
  Please note that not all providers support all values. Check the corresponding docs of the provider for supported values.

`prompt`

* is required

* cannot be null

### prompt Type

`string`

## scopes

`scopes` is a list of scopes requested from the provider that specify the level of access an application has to
a user's resources on a server, defining what actions the app can perform on behalf of the user.

Required if the provider is `enabled`.

`scopes`

* is required

* cannot be null

### scopes Type

`string[]`

## secret

`secret` is the client secret for the OAuth/OIDC client. Must be obtained from the provider.

Required if the provider is `enabled`.

`secret`

* is required

* cannot be null

### secret Type

`string`

## token\_endpoint

URL of the provider's token endpoint URL where an application exchanges an authorization code for an access
token, which is used to authenticate API requests on behalf of the end-user.

Required if `use_discovery` is false or omitted.

`token_endpoint`

* is required

* cannot be null

### token\_endpoint Type

`string`

## use\_discovery

`use_discovery` determines if configuration information about an OpenID Connect (OIDC) provider, such as
endpoint URLs and supported features,should be automatically retrieved, from a well-known
URL (typically /.well-known/openid-configuration).

`use_discovery`

* is required

* cannot be null

### use\_discovery Type

`boolean`

### use\_discovery Default Value

The default value is:

```json
true
```

## userinfo\_endpoint

URL of the provider's endpoint that returns claims about an authenticated end-user.

Required if `use_discovery` is false or omitted.

`userinfo_endpoint`

* is required

* cannot be null

### userinfo\_endpoint Type

`string`
