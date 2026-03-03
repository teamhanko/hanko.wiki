## Version

`v2.5.0`


## emails Type

`object` ([emails](config-properties-emails))

# emails Properties

| Property                                         | Type      | Required | Nullable       | Defined by                                                                                                                                                                             |
| :----------------------------------------------- | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [require\_verification](#require_verification)   | `boolean` | Optional | cannot be null | [Config](config-properties-emails-properties-require_verification "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/emails/properties/require_verification") |
| [max\_num\_of\_addresses](#max_num_of_addresses) | `integer` | Optional | cannot be null | [Config](config-properties-emails-properties-max_num_of_addresses "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/emails/properties/max_num_of_addresses") |

## require\_verification

Deprecated. Use `email.require_verification` instead.

`require_verification`

* is optional

* cannot be null

### require\_verification Type

`boolean`

### require\_verification Default Value

The default value is:

```json
true
```

## max\_num\_of\_addresses

Deprecated. Use `email.limit` instead.

`max_num_of_addresses`

* is optional

* cannot be null

### max\_num\_of\_addresses Type

`integer`

### max\_num\_of\_addresses Default Value

The default value is:

```json
5
```
