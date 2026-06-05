## Version

`v2.7.0`


## session Type

`object` ([session](config-properties-session))

# session Properties

| Property                                                 | Type      | Required | Nullable       | Defined by                                                                                                                                                                                       |
| :------------------------------------------------------- | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [allow\_revocation](#allow_revocation)                   | `boolean` | Optional | cannot be null | [Config](config-properties-session-properties-allow_revocation "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/session/properties/allow_revocation")                 |
| [audience](#audience)                                    | `array`   | Optional | cannot be null | [Config](config-properties-session-properties-audience "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/session/properties/audience")                                 |
| [acquire\_ip\_address](#acquire_ip_address)              | `boolean` | Optional | cannot be null | [Config](config-properties-session-properties-acquire_ip_address "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/session/properties/acquire_ip_address")             |
| [acquire\_user\_agent](#acquire_user_agent)              | `boolean` | Optional | cannot be null | [Config](config-properties-session-properties-acquire_user_agent "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/session/properties/acquire_user_agent")             |
| [cookie](#cookie)                                        | `object`  | Optional | cannot be null | [Config](config-properties-session-properties-cookie "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/session/properties/cookie")                                     |
| [enable\_auth\_token\_header](#enable_auth_token_header) | `boolean` | Optional | cannot be null | [Config](config-properties-session-properties-enable_auth_token_header "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/session/properties/enable_auth_token_header") |
| [issuer](#issuer)                                        | `string`  | Optional | cannot be null | [Config](config-properties-session-properties-issuer "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/session/properties/issuer")                                     |
| [lifespan](#lifespan)                                    | `string`  | Optional | cannot be null | [Config](config-properties-session-properties-lifespan "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/session/properties/lifespan")                                 |
| [limit](#limit)                                          | `integer` | Optional | cannot be null | [Config](config-properties-session-properties-limit "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/session/properties/limit")                                       |
| [show\_on\_profile](#show_on_profile)                    | `boolean` | Optional | cannot be null | [Config](config-properties-session-properties-show_on_profile "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/session/properties/show_on_profile")                   |
| [server\_side](#server_side)                             | `object`  | Optional | cannot be null | [Config](config-properties-session-properties-server_side "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/session/properties/server_side")                           |
| [jwt\_template](#jwt_template)                           | `object`  | Optional | cannot be null | [Config](config-properties-session-properties-jwt_template "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/session/properties/jwt_template")                         |
| [idle\_timeout](#idle_timeout)                           | `string`  | Optional | cannot be null | [Config](config-properties-session-properties-idle_timeout "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/session/properties/idle_timeout")                         |

## allow\_revocation

`allow_revocation` allows users to revoke their own sessions.

`allow_revocation`

* is optional

* cannot be null

### allow\_revocation Type

`boolean`

### allow\_revocation Default Value

The default value is:

```json
true
```

## audience

`audience` is a list of strings that identifies the recipients that the JWT is intended for.
The audiences are placed in the `aud` claim of the JWT.
If not set, it defaults to the value of the`webauthn.relying_party.id` configuration parameter.

`audience`

* is optional

* cannot be null

### audience Type

`string[]`

## acquire\_ip\_address

`acquire_ip_address` stores the user's IP address in the database.

`acquire_ip_address`

* is optional

* cannot be null

### acquire\_ip\_address Type

`boolean`

### acquire\_ip\_address Default Value

The default value is:

```json
true
```

## acquire\_user\_agent

`acquire_user_agent` stores the user's user agent in the database.

`acquire_user_agent`

* is optional

* cannot be null

### acquire\_user\_agent Type

`boolean`

### acquire\_user\_agent Default Value

The default value is:

```json
true
```

## cookie

`cookie` contains configuration for the session cookie issued on successful registration or login.

`cookie`

* is optional

* cannot be null

### cookie Type

`object` ([Details](config-properties-session-properties-cookie))

## enable\_auth\_token\_header

`enable_auth_token_header` determines whether a session token (JWT) is returned in an `X-Auth-Token`
header after a successful authentication. This option should be set to `true` if API and client applications
run on different domains.

`enable_auth_token_header`

* is optional

* cannot be null

### enable\_auth\_token\_header Type

`boolean`

### enable\_auth\_token\_header Default Value

The default value is:

```json
false
```

## issuer

`issuer` is a string that identifies the principal (human user, an organization, or a service)
that issued the JWT. Its value is set in the `iss` claim of a JWT.

`issuer`

* is optional

* cannot be null

### issuer Type

`string`

## lifespan

`lifespan` determines the maximum duration for which a session token (JWT) is valid. It must be a (possibly signed) sequence of decimal
numbers, each with optional fraction and a unit suffix, such as "300ms", "-1.5h" or "2h45m".
Valid time units are "ns", "us" (or "µs"), "ms", "s", "m", "h".

`lifespan`

* is optional

* cannot be null

### lifespan Type

`string`

### lifespan Default Value

The default value is:

```json
"12h"
```

## limit

`limit` determines the maximum number of server-side sessions a user can have. When the limit is exceeded,
older sessions are invalidated.

`limit`

* is optional

* cannot be null

### limit Type

`integer`

### limit Default Value

The default value is:

```json
5
```

## show\_on\_profile

`show_on_profile` indicates that the sessions should be listed on the profile.

`show_on_profile`

* is optional

* cannot be null

### show\_on\_profile Type

`boolean`

### show\_on\_profile Default Value

The default value is:

```json
true
```

## server\_side

Deprecated. Use settings in parent object.
`server_side` contains configuration for server-side sessions.

`server_side`

* is optional

* cannot be null

### server\_side Type

`object` ([Details](config-properties-session-properties-server_side))

## jwt\_template

`jwt_template` defines a template for adding custom `claims` to session JWTs.

These claims are processed at JWT generation time and can include static values,
templated strings using Go's text/template syntax, or nested structures (maps and slices).

The template has access to user data via the `.User` field, which includes:

* `.User.UserID`: The user's unique ID (string)
* `.User.Email`: Email details (optional, with `.Address`, `.IsPrimary`, `.IsVerified`)
* `.User.Username`: The user's username (string, optional)

Claims that fail to process (e.g., due to invalid templates) are logged and skipped,
ensuring JWT generation continues without interruption.

Example usage in YAML configuration:

```yaml
session:
  lifespan: 24h
  jwt_template:
    claims:
      role: "user"                               # Static value
      user_email: "{{.User.Email.Address}}"      # Templated string
      is_verified: "{{.User.Email.IsVerified}}"  # Boolean from user data
      metadata:                                  # Nested map
        source: "hanko"
        greeting: "Hello {{.User.Username}}"
      scopes:                                    # Slice with templated value
        - "read"
        - "write"
        - "{{if .User.Email.IsVerified}}admin{{else}}basic{{end}}"
```

In this example:

* `role` is a static string ("user").
* `user_email` dynamically inserts the user's email address.
* `is_verified` inserts a boolean indicating email verification status.
* `metadata` is a nested map with a static `source` and a templated `greeting`.
* `scopes` is a slice combining static values and a conditional template.

Notes:

* Claims with the following keys will be ignored because they are currently added to the JWT
  by default:
  * sub
  * iat
  * exp
  * aud
  * iss
  * email
  * username
  * session\_id
* Templates must be valid Go `text/template` syntax. Invalid templates are logged and ignored.
* Boolean strings ("true" or "false") from templates are automatically converted to actual booleans.
* Use conditionals (e.g., `{{if .User.Email}}`) to handle optional fields safely.

For more details on template syntax, see: <https://pkg.go.dev/text/template>

`jwt_template`

* is optional

* cannot be null

### jwt\_template Type

`object` ([Details](config-properties-session-properties-jwt_template))

## idle\_timeout

IdleTimeout specifies the duration a session can remain idle before being automatically terminated.
It must be a (possibly signed) sequence of decimal
numbers, each with optional fraction and a unit suffix, such as "300ms", "-1.5h" or "2h45m".
Valid time units are "ns", "us" (or "µs"), "ms", "s", "m", "h".

`idle_timeout`

* is optional

* cannot be null

### idle\_timeout Type

`string`

### idle\_timeout Default Value

The default value is:

```json
"0"
```
