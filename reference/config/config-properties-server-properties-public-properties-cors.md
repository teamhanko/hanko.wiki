## Version

`v2.7.0`


## cors Type

`object` ([cors](config-properties-server-properties-public-properties-cors))

# cors Properties

| Property                                                             | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                                                                     |
| :------------------------------------------------------------------- | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [allow\_origins](#allow_origins)                                     | `array`   | Optional | cannot be null | [Config](config-properties-server-properties-public-properties-cors-properties-allow_origins "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/server/properties/public/properties/cors/properties/allow_origins")                                   |
| [unsafe\_wildcard\_origin\_allowed](#unsafe_wildcard_origin_allowed) | `boolean` | Optional | cannot be null | [Config](config-properties-server-properties-public-properties-cors-properties-unsafe_wildcard_origin_allowed "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/server/properties/public/properties/cors/properties/unsafe_wildcard_origin_allowed") |

## allow\_origins

`allow_origins` determines the value of the Access-Control-Allow-Origin
response header. This header defines a list of [origins](https://developer.mozilla.org/en-US/docs/Glossary/Origin)
that may access the resource.

The wildcard characters `*` and `?` are supported and are converted to regex fragments `.*` and `.` accordingly.

`allow_origins`

* is optional

* cannot be null

### allow\_origins Type

`string[]`

### allow\_origins Default Value

The default value is:

```json
[
  "http://localhost:8888"
]
```

## unsafe\_wildcard\_origin\_allowed

`unsafe_wildcard_origin_allowed` allows a wildcard `*` origin to be used with AllowCredentials
flag. In that case we consider any origin allowed and send it back to the client in an `Access-Control-Allow-Origin` header.

This is INSECURE and potentially leads to [cross-origin](https://portswigger.net/research/exploiting-cors-misconfigurations-for-bitcoins-and-bounties)
attacks. See also <https://github.com/labstack/echo/issues/2400> for discussion on the subject.

Optional. Default value is `false`.

`unsafe_wildcard_origin_allowed`

* is optional

* cannot be null

### unsafe\_wildcard\_origin\_allowed Type

`boolean` ([unsafe\_wildcard\_origin\_allowed](config-properties-server-properties-public-properties-cors-properties-unsafe_wildcard_origin_allowed))

### unsafe\_wildcard\_origin\_allowed Default Value

The default value is:

```json
false
```
