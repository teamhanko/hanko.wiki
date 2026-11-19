## Version

`v3.2.0`


## cookie Type

`object` ([Details](config-properties-session-properties-cookie))

# cookie Properties

| Property                | Type      | Required | Nullable       | Defined by                                                                                                                                                                                             |
| :---------------------- | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [domain](#domain)       | `string`  | Required | cannot be null | [Config](config-properties-session-properties-cookie-properties-domain "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/session/properties/cookie/properties/domain")       |
| [http_only](#http_only) | `boolean` | Required | cannot be null | [Config](config-properties-session-properties-cookie-properties-http_only "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/session/properties/cookie/properties/http_only") |
| [name](#name)           | `string`  | Required | cannot be null | [Config](config-properties-session-properties-cookie-properties-name "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/session/properties/cookie/properties/name")           |
| [retention](#retention) | `string`  | Required | cannot be null | [Config](config-properties-session-properties-cookie-properties-retention "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/session/properties/cookie/properties/retention") |
| [same_site](#same_site) | `string`  | Required | cannot be null | [Config](config-properties-session-properties-cookie-properties-same_site "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/session/properties/cookie/properties/same_site") |
| [secure](#secure)       | `boolean` | Required | cannot be null | [Config](config-properties-session-properties-cookie-properties-secure "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/session/properties/cookie/properties/secure")       |

## domain

`domain` is the domain the cookie will be bound to. Works for subdomains, but not cross-domain.
See the `session.enable_auth_token_header` configuration instead if the API and the client application run on
different domains.

`domain`

* is required

* cannot be null

### domain Type

`string`

### domain Default Value

The default value is:

```json
"hanko"
```

## http_only

`http_only` determines whether cookies are HTTP only or accessible by Javascript.

`http_only`

* is required

* cannot be null

### http_only Type

`boolean`

### http_only Default Value

The default value is:

```json
true
```

## name

`name` is the name of the cookie.

`name`

* is required

* cannot be null

### name Type

`string`

### name Default Value

The default value is:

```json
"hanko"
```

## retention

`retention` determines the retention behavior of authentication cookies.

`retention`

* is required

* cannot be null

### retention Type

`string`

### retention Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value          | Explanation                                                                                                                                           |    |    |
| :------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------- | :- | :- |
| `"session"`    | Issues a temporary cookie that lasts for the duration of the browser session.                                                                         |
| `"persistent"` | Issues a cookie that remains stored on the user's device until it reaches its expiration date.                                                        |
| `"prompt"`     | Allows the user to choose whether to stay signed in. If the user selects 'Stay signed in', a persistent cookie is issued; a session cookie otherwise. |

### retention Default Value

The default value is:

```json
"persistent"
```

## same_site

`same_site` controls whether a cookie is sent with cross-site requests.
See [here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#samesitesamesite-value) for
more details.

`same_site`

* is required

* cannot be null

### same_site Type

`string`

### same_site Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value      | Explanation |    |    |
| :--------- | :---------- | :- | :- |
| `"strict"` |             |
| `"lax"`    |             |
| `"none"`   |             |

### same_site Default Value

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

* is required

* cannot be null

### secure Type

`boolean`

### secure Default Value

The default value is:

```json
true
```
