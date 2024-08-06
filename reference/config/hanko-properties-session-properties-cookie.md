# cookie Properties

| Property                 | Type      | Required | Nullable       | Defined by                                                                                                                                                                                         |
| :----------------------- | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [domain](#domain)        | `string`  | Optional | cannot be null | [Config](hanko-properties-session-properties-cookie-properties-domain "https://github.com/teamhanko/hanko/backend/config/config#/properties/session/properties/cookie/properties/domain")       |
| [http\_only](#http_only) | `boolean` | Optional | cannot be null | [Config](hanko-properties-session-properties-cookie-properties-http_only "https://github.com/teamhanko/hanko/backend/config/config#/properties/session/properties/cookie/properties/http_only") |
| [name](#name)            | `string`  | Optional | cannot be null | [Config](hanko-properties-session-properties-cookie-properties-name "https://github.com/teamhanko/hanko/backend/config/config#/properties/session/properties/cookie/properties/name")           |
| [same\_site](#same_site) | `string`  | Optional | cannot be null | [Config](hanko-properties-session-properties-cookie-properties-same_site "https://github.com/teamhanko/hanko/backend/config/config#/properties/session/properties/cookie/properties/same_site") |
| [secure](#secure)        | `boolean` | Optional | cannot be null | [Config](hanko-properties-session-properties-cookie-properties-secure "https://github.com/teamhanko/hanko/backend/config/config#/properties/session/properties/cookie/properties/secure")       |

## domain

`domain` is the domain the cookie will be bound to. Works for subdomains, but not cross-domain.
See the `session.enable_auth_token_header` configuration instead if the API and the client application run on
different domains.

`domain`

* is optional

* Type: `string`

* cannot be null

### domain Default Value

The default value is:

```json
"hanko"
```

## http\_only

`http_only` determines whether cookies are HTTP only or accessible by Javascript.

`http_only`

* is optional

* Type: `boolean`

* cannot be null

### http\_only Default Value

The default value is:

```json
true
```

## name

`name` is the name of the cookie.

`name`

* is optional

* Type: `string`

* cannot be null

### name Default Value

The default value is:

```json
"hanko"
```

## same\_site

`same_site` controls whether a cookie is sent with cross-site requests.
See [here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#samesitesamesite-value) for
more details.

`same_site`

* is optional

* Type: `string`

* cannot be null

### same\_site Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value      | Explanation |
| :--------- | :---------- |
| `"strict"` |             |
| `"lax"`    |             |
| `"none"`   |             |

### same\_site Default Value

The default value is:

```json
"strict"
```

## secure

`secure` indicates whether the cookie is sent to the server only when a request is made with the https: scheme
(except on localhost).

NOTE: `secure` must be set to `false` when working on `localhost` and with the Safari browser because it does
not store secure cookies on `localhost`.

`secure`

* is optional

* Type: `boolean`

* cannot be null

### secure Default Value

The default value is:

```json
true
```
