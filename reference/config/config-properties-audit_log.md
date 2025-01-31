## Version

`v1.3.3-beta`


## audit\_log Type

`object` ([audit\_log](config-properties-audit_log))

# audit\_log Properties

| Property                           | Type      | Required | Nullable       | Defined by                                                                                                                                                                    |
| :--------------------------------- | :-------- | :------- | :------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [console\_output](#console_output) | `object`  | Optional | cannot be null | [Config](config-properties-audit_log-properties-console_output "https://github.com/teamhanko/hanko/backend/config/config#/properties/audit_log/properties/console_output") |
| [mask](#mask)                      | `boolean` | Optional | cannot be null | [Config](config-properties-audit_log-properties-mask "https://github.com/teamhanko/hanko/backend/config/config#/properties/audit_log/properties/mask")                     |
| [storage](#storage)                | `object`  | Optional | cannot be null | [Config](config-properties-audit_log-properties-storage "https://github.com/teamhanko/hanko/backend/config/config#/properties/audit_log/properties/storage")               |

## console\_output

`console_output` controls audit log console output.

`console_output`

* is optional

* cannot be null

### console\_output Type

`object` ([console\_output](config-properties-audit_log-properties-console_output))

## mask

`mask` determines whether sensitive information (usernames, emails) should be masked in the audit log output.

This configuration applies to logs written to the console as well as persisted logs.

`mask`

* is optional

* cannot be null

### mask Type

`boolean`

### mask Default Value

The default value is:

```json
true
```

## storage

`storage` controls audit log retention.

`storage`

* is optional

* cannot be null

### storage Type

`object` ([Details](config-properties-audit_log-properties-storage))
