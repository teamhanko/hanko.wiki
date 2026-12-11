## Version

`v3.2.2`


## additionalProperties Type

`object` ([custom_provider](config-properties-third_party-properties-custom_providers-custom_provider))

conditional

* if: [Untitled undefined type in Config](config-properties-third_party-properties-custom_providers-custom_provider-if "check type definition")

* then: [Untitled undefined type in Config](config-properties-third_party-properties-custom_providers-custom_provider-then "check type definition")

* else: [Untitled undefined type in Config](config-properties-third_party-properties-custom_providers-custom_provider-else "check type definition")

# additionalProperties Properties

| Property                                          | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                                                                                        |
| :------------------------------------------------ | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [acr_values](#acr_values)                         | `array`   | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-acr_values "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/acr_values")                         |
| [allow_linking](#allow_linking)                   | `boolean` | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-allow_linking "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/allow_linking")                   |
| [attribute_mapping](#attribute_mapping)           | `object`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-attribute_mapping "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/attribute_mapping")           |
| [custom_claim_mapping](#custom_claim_mapping)     | `object`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-custom_claim_mapping "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/custom_claim_mapping")     |
| [authorization_endpoint](#authorization_endpoint) | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-authorization_endpoint "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/authorization_endpoint") |
| [issuer](#issuer)                                 | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-issuer "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/issuer")                                 |
| [client_id](#client_id)                           | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-client_id "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/client_id")                           |
| [display_name](#display_name)                     | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-display_name "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/display_name")                     |
| [enabled](#enabled)                               | `boolean` | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-enabled "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/enabled")                               |
| [prompt](#prompt)                                 | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-prompt "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/prompt")                                 |
| [scopes](#scopes)                                 | `array`   | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-scopes "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/scopes")                                 |
| [secret](#secret)                                 | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-secret "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/secret")                                 |
| [token_endpoint](#token_endpoint)                 | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-token_endpoint "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/token_endpoint")                 |
| [use_discovery](#use_discovery)                   | `boolean` | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-use_discovery "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/use_discovery")                   |
| [userinfo_endpoint](#userinfo_endpoint)           | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-custom_providers-custom_provider-properties-userinfo_endpoint "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/custom_providers/additionalProperties/properties/userinfo_endpoint")           |

## acr_values

`acr_values` is a list of strings that specifies the Authentication Context Class Reference values that the
Authorization Server is being requested to use for processing this Authentication Request.

`acr_values`

* is required

* cannot be null

### acr_values Type

`string[]`

## allow_linking

`allow_linking` indicates whether existing accounts can be automatically linked with this provider.

Linking is based on matching one of the email addresses of an existing user account with the (primary)
email address of the third party provider account.

`allow_linking`

* is required

* cannot be null

### allow_linking Type

`boolean`

### allow_linking Default Value

The default value is:

```yaml
false
```

## attribute_mapping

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
that provider claims can be mapped into.

Mappings are one-to-one mappings, complex mappings (e.g. mapping concatenations of two claims) are not possible.

`attribute_mapping`

* is required

* cannot be null

### attribute_mapping Type

`object` ([Details](config-properties-third_party-properties-custom_providers-custom_provider-properties-attribute_mapping))

## custom_claim_mapping

`custom_claim_mapping` maps tenant-defined custom claims (key, declared under
custom_claims.definitions) to provider claim names (value) - deliberately separate from
`attribute_mapping` above, which has different semantics (renames a provider claim into
a standard slot and removes the original; this instead resolves a value for a claim the
tenant declared, and leaves the provider's own claims untouched).

The value may be a plain top-level claim name, or a gjson path
(<https://github.com/tidwall/gjson#path-syntax>) to reach into a nested provider claim,
e.g. `address.locality` for a claim shaped like `{"address": {"locality": "Hamburg"}}`.
Whatever the path resolves to must still be a single value or a list of values matching
the target custom claim's declared type (string/number/boolean/string_list) - resolving
to a JSON object or a list of objects is treated as a coercion failure like any other
(logged and skipped, never fails the login), not stored as-is. An admin who wants such a
nested provider claim represented as a nested structure in the session JWT can still
declare several flat custom claims (one per leaf field) and recompose them into a nested
shape in session.jwt_template.claims, which already supports arbitrary nested map
literals with templated leaves.

`custom_claim_mapping`

* is required

* cannot be null

### custom_claim_mapping Type

`object` ([Details](config-properties-third_party-properties-custom_providers-custom_provider-properties-custom_claim_mapping))

## authorization_endpoint

URL of the provider's authorization endpoint where the end-user is redirected to authenticate and grant consent for
an application to access their resources.

Required if `use_discovery` is false or omitted.

`authorization_endpoint`

* is required

* cannot be null

### authorization_endpoint Type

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

## client_id

`client_id` is the ID of the OAuth/OIDC client. Must be obtained from the provider.

Required if the provider is `enabled`.

`client_id`

* is required

* cannot be null

### client_id Type

`string`

## display_name

`display_name` is the name of the provider that is intended to be shown to an end-user.

Required if the provider is `enabled`.

`display_name`

* is required

* cannot be null

### display_name Type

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

```yaml
false
```

## prompt

`prompt` specifies whether the Authorization Server prompts the End-User for reauthentication and consent.
Possible values are:

* login
* none
* consent
* select_account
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

## token_endpoint

URL of the provider's token endpoint URL where an application exchanges an authorization code for an access
token, which is used to authenticate API requests on behalf of the end-user.

Required if `use_discovery` is false or omitted.

`token_endpoint`

* is required

* cannot be null

### token_endpoint Type

`string`

## use_discovery

`use_discovery` determines if configuration information about an OpenID Connect (OIDC) provider, such as
endpoint URLs and supported features,should be automatically retrieved, from a well-known
URL (typically /.well-known/openid-configuration).

`use_discovery`

* is required

* cannot be null

### use_discovery Type

`boolean`

### use_discovery Default Value

The default value is:

```yaml
true
```

## userinfo_endpoint

URL of the provider's endpoint that returns claims about an authenticated end-user.

Required if `use_discovery` is false or omitted.

`userinfo_endpoint`

* is required

* cannot be null

### userinfo_endpoint Type

`string`
