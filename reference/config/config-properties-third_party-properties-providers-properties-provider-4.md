## Version

`v3.2.2`


## linkedin Type

`object` ([provider](config-properties-third_party-properties-providers-properties-provider-4))

conditional

* if: [Untitled undefined type in Config](config-properties-third_party-properties-providers-properties-provider-4-if "check type definition")

* then: [Untitled undefined type in Config](config-properties-third_party-properties-providers-properties-provider-4-then "check type definition")

* else: [Untitled undefined type in Config](config-properties-third_party-properties-providers-properties-provider-4-else "check type definition")

# linkedin Properties

| Property                        | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                                                             |
| :------------------------------ | :-------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [allow_linking](#allow_linking) | `boolean` | Required | cannot be null | [Config](config-properties-third_party-properties-providers-properties-provider-4-properties-allow_linking "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/providers/properties/linkedin/properties/allow_linking") |
| [client_id](#client_id)         | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-providers-properties-provider-4-properties-client_id "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/providers/properties/linkedin/properties/client_id")         |
| [enabled](#enabled)             | `boolean` | Required | cannot be null | [Config](config-properties-third_party-properties-providers-properties-provider-4-properties-enabled "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/providers/properties/linkedin/properties/enabled")             |
| [prompt](#prompt)               | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-providers-properties-provider-4-properties-prompt "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/providers/properties/linkedin/properties/prompt")               |
| [secret](#secret)               | `string`  | Required | cannot be null | [Config](config-properties-third_party-properties-providers-properties-provider-4-properties-secret "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party/properties/providers/properties/linkedin/properties/secret")               |

## allow_linking

`allow_linking` indicates whether existing accounts can be automatically linked with this provider.

Linking is based on matching one of the email addresses of an existing user account with the (primary)
email address of the third party provider account.

`allow_linking`

* is required

* cannot be null

### allow_linking Type

`boolean`

## client_id

`client_id` is the ID of the OAuth/OIDC client. Must be obtained from the provider.

Required if the provider is `enabled`.

`client_id`

* is required

* cannot be null

### client_id Type

`string`

## enabled

`enabled` determines whether this provider is enabled.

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

## secret

`secret` is the client secret for the OAuth/OIDC client. Must be obtained from the provider.

Required if the provider is `enabled`.

`secret`

* is required

* cannot be null

### secret Type

`string`
