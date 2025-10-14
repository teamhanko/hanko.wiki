## Version

`v2.2.0`


## linkedin Type

`object` ([provider](config-properties-third_party-properties-providers-properties-provider-4))

# linkedin Properties

| Property                         | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                                                             |
| :------------------------------- | :-------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [allow\_linking](#allow_linking) | `boolean` | Optional | cannot be null | [Config](config-properties-third_party-properties-providers-properties-provider-4-properties-allow_linking "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/third_party/properties/providers/properties/linkedin/properties/allow_linking") |
| [client\_id](#client_id)         | `string`  | Optional | cannot be null | [Config](config-properties-third_party-properties-providers-properties-provider-4-properties-client_id "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/third_party/properties/providers/properties/linkedin/properties/client_id")         |
| [enabled](#enabled)              | `boolean` | Optional | cannot be null | [Config](config-properties-third_party-properties-providers-properties-provider-4-properties-enabled "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/third_party/properties/providers/properties/linkedin/properties/enabled")             |
| [prompt](#prompt)                | `string`  | Optional | cannot be null | [Config](config-properties-third_party-properties-providers-properties-provider-4-properties-prompt "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/third_party/properties/providers/properties/linkedin/properties/prompt")               |
| [secret](#secret)                | `string`  | Optional | cannot be null | [Config](config-properties-third_party-properties-providers-properties-provider-4-properties-secret "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/third_party/properties/providers/properties/linkedin/properties/secret")               |

## allow\_linking

`allow_linking` indicates whether existing accounts can be automatically linked with this provider.

Linking is based on matching one of the email addresses of an existing user account with the (primary)
email address of the third party provider account.

`allow_linking`

* is optional

* cannot be null

### allow\_linking Type

`boolean`

## client\_id

`client_id` is the ID of the OAuth/OIDC client. Must be obtained from the provider.

Required if the provider is `enabled`.

`client_id`

* is optional

* cannot be null

### client\_id Type

`string`

## enabled

`enabled` determines whether this provider is enabled.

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

## prompt

`prompt` specifies whether the Authorization Server prompts the End-User for reauthentication and consent.
Possible values are:

* login
* none
* consent
* select\_account
  Please note that not all providers support all values. Check the corresponding docs of the provider for supported values.

`prompt`

* is optional

* cannot be null

### prompt Type

`string`

### prompt Default Value

The default value is:

```json
"consent"
```

## secret

`secret` is the client secret for the OAuth/OIDC client. Must be obtained from the provider.

Required if the provider is `enabled`.

`secret`

* is optional

* cannot be null

### secret Type

`string`
