## Version

`v2.4.1`


## third\_party Type

`object` ([third\_party](config-properties-third_party))

# third\_party Properties

| Property                                          | Type     | Required | Nullable       | Defined by                                                                                                                                                                                         |
| :------------------------------------------------ | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [providers](#providers)                           | `object` | Optional | cannot be null | [Config](config-properties-third_party-properties-providers "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/third_party/properties/providers")                         |
| [custom\_providers](#custom_providers)            | `object` | Optional | cannot be null | [Config](config-properties-third_party-properties-custom_providers "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/third_party/properties/custom_providers")           |
| [redirect\_url](#redirect_url)                    | `string` | Optional | cannot be null | [Config](config-properties-third_party-properties-redirect_url "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/third_party/properties/redirect_url")                   |
| [error\_redirect\_url](#error_redirect_url)       | `string` | Optional | cannot be null | [Config](config-properties-third_party-properties-error_redirect_url "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/third_party/properties/error_redirect_url")       |
| [default\_redirect\_url](#default_redirect_url)   | `string` | Optional | cannot be null | [Config](config-properties-third_party-properties-default_redirect_url "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/third_party/properties/default_redirect_url")   |
| [allowed\_redirect\_urls](#allowed_redirect_urls) | `array`  | Optional | cannot be null | [Config](config-properties-third_party-properties-allowed_redirect_urls "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/third_party/properties/allowed_redirect_urls") |

## providers

`providers` contains the configurations for the available OAuth/OIDC identity providers.

`providers`

* is optional

* cannot be null

### providers Type

`object` ([providers](config-properties-third_party-properties-providers))

## custom\_providers

\`custom\_providers contains the configurations for custom OAuth/OIDC identity providers.

`custom_providers`

* is optional

* cannot be null

### custom\_providers Type

`object` ([custom\_providers](config-properties-third_party-properties-custom_providers))

## redirect\_url

`redirect_url` is the URL the third party provider redirects to with an authorization code. Must consist of the base URL
of your running Hanko backend instance and the `callback` endpoint of the API,
i.e. `{YOUR_BACKEND_INSTANCE}/thirdparty/callback.`

Required if any of the [`providers`](#providers) are `enabled`.

`redirect_url`

* is optional

* cannot be null

### redirect\_url Type

`string`

### redirect\_url Examples

```yaml
https://yourinstance.com/thirdparty/callback

```

## error\_redirect\_url

`error_redirect_url` is the URL the backend redirects to if an error occurs during third party sign-in.
Errors are provided as 'error' and 'error\_description' query params in the redirect location URL.

When using the Hanko web components it should be the URL of the page that embeds the web component such that
errors can be processed properly by the web component.

You do not have to add this URL to the 'allowed\_redirect\_urls', it is automatically included when validating
redirect URLs.

Required if any of the [`providers`](#providers) are `enabled`. Must not have trailing slash.

`error_redirect_url`

* is optional

* cannot be null

### error\_redirect\_url Type

`string`

## default\_redirect\_url

`default_redirect_url` is the URL the backend redirects to after it successfully verified
the response from any third party provider.

Must not have trailing slash.

`default_redirect_url`

* is optional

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

See [here](https://pkg.go.dev/github.com/gobwas/glob#Compile) for more on globbing.

Must not be empty if any of the [`providers`](#providers) are `enabled`. URLs in the list must not have a trailing slash.

`allowed_redirect_urls`

* is optional

* cannot be null

### allowed\_redirect\_urls Type

`string[]`

### allowed\_redirect\_urls Constraints

**minimum number of items**: the minimum number of items for this array is: `1`
