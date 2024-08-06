# database Properties

| Property              | Type     | Required | Nullable       | Defined by                                                                                                                                                     |
| :-------------------- | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [database](#database) | `string` | Optional | cannot be null | [Config](hanko-properties-database-properties-database "https://github.com/teamhanko/hanko/backend/config/config#/properties/database/properties/database") |
| [dialect](#dialect)   | `string` | Optional | cannot be null | [Config](hanko-properties-database-properties-dialect "https://github.com/teamhanko/hanko/backend/config/config#/properties/database/properties/dialect")   |
| [host](#host)         | `string` | Optional | cannot be null | [Config](hanko-properties-database-properties-host "https://github.com/teamhanko/hanko/backend/config/config#/properties/database/properties/host")         |
| [password](#password) | `string` | Optional | cannot be null | [Config](hanko-properties-database-properties-password "https://github.com/teamhanko/hanko/backend/config/config#/properties/database/properties/password") |
| [port](#port)         | `string` | Optional | cannot be null | [Config](hanko-properties-database-properties-port "https://github.com/teamhanko/hanko/backend/config/config#/properties/database/properties/port")         |
| [url](#url)           | `string` | Optional | cannot be null | [Config](hanko-properties-database-properties-url "https://github.com/teamhanko/hanko/backend/config/config#/properties/database/properties/url")           |
| [user](#user)         | `string` | Optional | cannot be null | [Config](hanko-properties-database-properties-user "https://github.com/teamhanko/hanko/backend/config/config#/properties/database/properties/user")         |

## database

`database` determines the name of the database schema to use.

`database`

* is optional

* Type: `string`

* cannot be null

### database Default Value

The default value is:

```json
"hanko"
```

## dialect

`dialect` is the name of the database system to use.

`dialect`

* is optional

* Type: `string`

* cannot be null

### dialect Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value         | Explanation |
| :------------ | :---------- |
| `"postgres"`  |             |
| `"mysql"`     |             |
| `"mariadb"`   |             |
| `"cockroach"` |             |

### dialect Default Value

The default value is:

```json
"postgres"
```

## host

`host` is the host the database system is running on.

`host`

* is optional

* Type: `string`

* cannot be null

### host Default Value

The default value is:

```json
"localhost"
```

## password

`password` is the password for the database user to use for connecting to the database.

`password`

* is optional

* Type: `string`

* cannot be null

### password Default Value

The default value is:

```json
"hanko"
```

## port

`port` is the port the database system is running on.

`port`

* is optional

* Type: `string`

* cannot be null

### port Default Value

The default value is:

```json
"5432"
```

## url

`url` is a datasource connection string. It can be used instead of the rest of the database configuration
options. If this `url` is set then it is prioritized, i.e. the rest of the options, if set, have no effect.

Schema: `dialect://username:password@host:port/database`

`url`

* is optional

* Type: `string`

* cannot be null

### url Examples

```yaml
postgres://hanko:hanko@localhost:5432/hanko

```

## user

`user` is the database user to use for connecting to the database.

`user`

* is optional

* Type: `string`

* cannot be null

### user Default Value

The default value is:

```json
"hanko"
```
