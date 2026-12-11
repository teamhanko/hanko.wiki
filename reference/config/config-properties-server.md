## Version

`v3.2.2`


## server Type

`object` ([server](config-properties-server))

# server Properties

| Property                  | Type     | Required | Nullable       | Defined by                                                                                                                                                         |
| :------------------------ | :------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [public](#public)         | `object` | Optional | cannot be null | [Config](config-properties-server-properties-public "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/server/properties/public")         |
| [admin](#admin)           | `object` | Optional | cannot be null | [Config](config-properties-server-properties-admin "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/server/properties/admin")           |
| [management](#management) | `object` | Optional | cannot be null | [Config](config-properties-server-properties-management "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/server/properties/management") |
| [ip](#ip)                 | `object` | Optional | cannot be null | [Config](config-properties-server-properties-ip "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/server/properties/ip")                 |

## public

`public` contains the server configuration for the public API.

`public`

* is optional

* cannot be null

### public Type

`object` ([public](config-properties-server-properties-public))

## admin

`admin` contains the server configuration for the admin API.

`admin`

* is optional

* cannot be null

### admin Type

`object` ([admin](config-properties-server-properties-admin))

## management

`management` contains the server configuration for the management API.

`management`

* is optional

* cannot be null

### management Type

`object` ([management](config-properties-server-properties-management))

## ip

`ip` configures how client IP addresses are resolved. This configuration is global and applies to public, admin,
and management APIs.

`ip`

* is optional

* cannot be null

### ip Type

`object` ([Details](config-properties-server-properties-ip))

conditional

* if: [Untitled undefined type in Config](config-properties-server-properties-ip-if "check type definition")

* then: [Untitled undefined type in Config](config-properties-server-properties-ip-then "check type definition")
