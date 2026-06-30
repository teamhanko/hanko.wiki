## Version

`v3.0.0`


## privacy Type

`object` ([privacy](config-properties-privacy))

# privacy Properties

| Property                                                              | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                   |
| :-------------------------------------------------------------------- | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [show\_account\_existence\_hints](#show_account_existence_hints)      | `boolean` | Required | cannot be null | [Config](config-properties-privacy-properties-show_account_existence_hints "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/privacy/properties/show_account_existence_hints")     |
| [only\_show\_actual\_login\_methods](#only_show_actual_login_methods) | `boolean` | Required | cannot be null | [Config](config-properties-privacy-properties-only_show_actual_login_methods "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/privacy/properties/only_show_actual_login_methods") |

## show\_account\_existence\_hints

`show_account_existence_hints` determines whether the user should get a user-friendly response rather than a privacy protecting one. E.g. on sign-up, when enabled the user will get "user already exists" response.
It only has an effect when emails are enabled.

`show_account_existence_hints`

* is required

* cannot be null

### show\_account\_existence\_hints Type

`boolean`

### show\_account\_existence\_hints Default Value

The default value is:

```json
false
```

## only\_show\_actual\_login\_methods

`only_show_actual_login_methods` determines whether the user will only be prompted with his configured login methods.
It only has an effect when emails are enabled, can be used for authentication and passwords are enabled.

`only_show_actual_login_methods`

* is required

* cannot be null

### only\_show\_actual\_login\_methods Type

`boolean`

### only\_show\_actual\_login\_methods Default Value

The default value is:

```json
false
```
