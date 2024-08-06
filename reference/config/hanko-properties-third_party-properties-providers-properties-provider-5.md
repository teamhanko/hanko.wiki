# microsoft Properties

| Property                         | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                                                          |
| :------------------------------- | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [allow\_linking](#allow_linking) | `boolean` | Optional | cannot be null | [Config](hanko-properties-third_party-properties-providers-properties-provider-5-properties-allow_linking "https://github.com/teamhanko/hanko/backend/config/config#/properties/third_party/properties/providers/properties/microsoft/properties/allow_linking") |
| [client\_id](#client_id)         | `string`  | Optional | cannot be null | [Config](hanko-properties-third_party-properties-providers-properties-provider-5-properties-client_id "https://github.com/teamhanko/hanko/backend/config/config#/properties/third_party/properties/providers/properties/microsoft/properties/client_id")         |
| [enabled](#enabled)              | `boolean` | Optional | cannot be null | [Config](hanko-properties-third_party-properties-providers-properties-provider-5-properties-enabled "https://github.com/teamhanko/hanko/backend/config/config#/properties/third_party/properties/providers/properties/microsoft/properties/enabled")             |
| [secret](#secret)                | `string`  | Optional | cannot be null | [Config](hanko-properties-third_party-properties-providers-properties-provider-5-properties-secret "https://github.com/teamhanko/hanko/backend/config/config#/properties/third_party/properties/providers/properties/microsoft/properties/secret")               |

## allow\_linking

`allow_linking` indicates whether existing accounts can be automatically linked with this provider.

Linking is based on matching one of the email addresses of an existing user account with the (primary)
email address of the third party provider account.

`allow_linking`

* is optional

* Type: `boolean`

* cannot be null

## client\_id

`client_id` is the ID of the OAuth/OIDC client. Must be obtained from the provider.

Required if the provider is `enabled`.

`client_id`

* is optional

* Type: `string`

* cannot be null

## enabled

`enabled` determines whether this provider is enabled.

`enabled`

* is optional

* Type: `boolean`

* cannot be null

## secret

`secret` is the client secret for the OAuth/OIDC client. Must be obtained from the provider.

Required if the provider is `enabled`.

`secret`

* is optional

* Type: `string`

* cannot be null
