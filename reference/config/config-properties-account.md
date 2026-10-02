## Version

`v3.1.1`


## account Type

`object` ([account](config-properties-account))

# account Properties

| Property                          | Type      | Required | Nullable       | Defined by                                                                                                                                                                   |
| :-------------------------------- | :-------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [allow_deletion](#allow_deletion) | `boolean` | Required | cannot be null | [Config](config-properties-account-properties-allow_deletion "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/account/properties/allow_deletion") |
| [allow_signup](#allow_signup)     | `boolean` | Required | cannot be null | [Config](config-properties-account-properties-allow_signup "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/account/properties/allow_signup")     |

## allow_deletion

`allow_deletion` determines whether users can delete their accounts.

`allow_deletion`

* is required

* cannot be null

### allow_deletion Type

`boolean`

### allow_deletion Default Value

The default value is:

```json
false
```

## allow_signup

`allow_signup` determines whether users are able to create new accounts.

`allow_signup`

* is required

* cannot be null

### allow_signup Type

`boolean`

### allow_signup Default Value

The default value is:

```json
true
```
