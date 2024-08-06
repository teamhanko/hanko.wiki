# emails Properties

| Property                                         | Type      | Required | Nullable       | Defined by                                                                                                                                                                         |
| :----------------------------------------------- | :-------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [require\_verification](#require_verification)   | `boolean` | Optional | cannot be null | [Config](hanko-properties-emails-properties-require_verification "https://github.com/teamhanko/hanko/backend/config/config#/properties/emails/properties/require_verification") |
| [max\_num\_of\_addresses](#max_num_of_addresses) | `integer` | Optional | cannot be null | [Config](hanko-properties-emails-properties-max_num_of_addresses "https://github.com/teamhanko/hanko/backend/config/config#/properties/emails/properties/max_num_of_addresses") |

## require\_verification

Deprecated. Use `email.require_verification` instead.

`require_verification`

* is optional

* Type: `boolean`

* cannot be null

### require\_verification Default Value

The default value is:

```json
true
```

## max\_num\_of\_addresses

Deprecated. Use `email.limit` instead.

`max_num_of_addresses`

* is optional

* Type: `integer`

* cannot be null

### max\_num\_of\_addresses Default Value

The default value is:

```json
5
```
