# audit\_log Properties

| Property                           | Type      | Required | Nullable       | Defined by                                                                                                                                                                   |
| :--------------------------------- | :-------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [console\_output](#console_output) | `object`  | Optional | cannot be null | [Config](hanko-properties-audit_log-properties-console_output "https://github.com/teamhanko/hanko/backend/config/config#/properties/audit_log/properties/console_output") |
| [mask](#mask)                      | `boolean` | Optional | cannot be null | [Config](hanko-properties-audit_log-properties-mask "https://github.com/teamhanko/hanko/backend/config/config#/properties/audit_log/properties/mask")                     |
| [storage](#storage)                | `object`  | Optional | cannot be null | [Config](hanko-properties-audit_log-properties-storage "https://github.com/teamhanko/hanko/backend/config/config#/properties/audit_log/properties/storage")               |

## console\_output

`console_output` controls audit log console output.

`console_output`

* is optional

* Type: `object` ([console\_output](hanko-properties-audit_log-properties-console_output))

* cannot be null

## mask

`mask` determines whether sensitive information (usernames, emails) should be masked in the audit log output.

This configuration applies to logs written to the console as well as persisted logs.

`mask`

* is optional

* Type: `boolean`

* cannot be null

### mask Default Value

The default value is:

```json
true
```

## storage

`storage` controls audit log retention.

`storage`

* is optional

* Type: `object` ([Details](hanko-properties-audit_log-properties-storage))

* cannot be null
