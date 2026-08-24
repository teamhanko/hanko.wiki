## Version

`v3.0.5`


## account Type

`object` ([account](config-properties-account))

# account Properties

| Property                           | Type      | Required | Nullable       | Defined by                                                                                                                                                                   |
| :--------------------------------- | :-------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [allow\_deletion](#allow_deletion) | `boolean` | Required | cannot be null | [Config](config-properties-account-properties-allow_deletion "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/account/properties/allow_deletion") |
| [allow\_signup](#allow_signup)     | `boolean` | Required | cannot be null | [Config](config-properties-account-properties-allow_signup "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/account/properties/allow_signup")     |

## allow\_deletion

`allow_deletion` determines whether users can delete their accounts.

`allow_deletion`

* is required

* cannot be null

### allow\_deletion Type

`boolean`

### allow\_deletion Default Value

The default value is:

```json
false
```

## allow\_signup

`allow_signup` determines whether users are able to create new accounts.

`allow_signup`

* is required

* cannot be null

### allow\_signup Type

`boolean`

### allow\_signup Default Value

The default value is:

```json
true
```
