## Version

`v3.0.0`


## saml Type

`object` ([saml](config-properties-saml))

# saml Properties

| Property                                          | Type      | Required | Nullable       | Defined by                                                                                                                                                                           |
| :------------------------------------------------ | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [enabled](#enabled)                               | `boolean` | Required | cannot be null | [Config](config-properties-saml-properties-enabled "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/enabled")                             |
| [endpoint\_url](#endpoint_url)                    | `string`  | Required | cannot be null | [Config](config-properties-saml-properties-endpoint_url "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/endpoint_url")                   |
| [audience\_uri](#audience_uri)                    | `string`  | Required | cannot be null | [Config](config-properties-saml-properties-audience_uri "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/audience_uri")                   |
| [default\_redirect\_url](#default_redirect_url)   | `string`  | Required | cannot be null | [Config](config-properties-saml-properties-default_redirect_url "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/default_redirect_url")   |
| [allowed\_redirect\_urls](#allowed_redirect_urls) | `array`   | Required | cannot be null | [Config](config-properties-saml-properties-allowed_redirect_urls "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/allowed_redirect_urls") |
| [options](#options)                               | `object`  | Required | cannot be null | [Config](config-properties-saml-properties-options "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/options")                             |
| [identity\_providers](#identity_providers)        | `array`   | Required | cannot be null | [Config](config-properties-saml-properties-identity_providers "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/identity_providers")       |

## enabled

`enabled` determines whether the SAML API endpoints are available.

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

## endpoint\_url

`endpoint` is URL at which the SAML endpoints like metadata, callback, etc. are available
(e.g. `{YOUR_BACKEND_INSTANCE}/api`).

Will be provided as metadata for IdP.

`endpoint_url`

* is required

* cannot be null

### endpoint\_url Type

`string`

## audience\_uri

`audience_uri` determines the intended recipient or audience for the SAML Assertion.

`audience_uri`

* is required

* cannot be null

### audience\_uri Type

`string`

## default\_redirect\_url

`default_redirect_url` is the URL to redirect to in case of errors or when no `allowed_redirect_url` is provided.

`default_redirect_url`

* is required

* cannot be null

### default\_redirect\_url Type

`string`

## allowed\_redirect\_urls

`allowed_redirect_urls` is a list of URLs the backend is allowed to redirect to after third party sign-in was
successful.

Supports wildcard matching through globbing. e.g. `https://*.example.com` will allow `https://foo.example.com`
and `https://bar.example.com` to be accepted.

Globbing is also supported for paths, e.g. `https://foo.example.com/*` will match `https://foo.example.com/page1`
and `https://foo.example.com/page2`.

A double asterisk (`**`) acts as a "super"-wildcard/match-all.

See [here](https://pkg.go.dev/github.com/gobwas/glob#Compile) for more on globbinh.

`allowed_redirect_urls`

* is required

* cannot be null

### allowed\_redirect\_urls Type

`string[]`

## options

`options` allows setting optional features for service provider operations.

`options`

* is required

* cannot be null

### options Type

`object` ([options](config-properties-saml-properties-options))

## identity\_providers

`identity_providers` is a list of SAML identity providers.

`identity_providers`

* is required

* cannot be null

### identity\_providers Type

`object[]` ([Details](config-properties-saml-properties-identity_providers-items))
