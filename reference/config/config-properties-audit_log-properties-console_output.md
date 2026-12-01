## Version

`v3.2.1`


## console_output Type

`object` ([console_output](config-properties-audit_log-properties-console_output))

# console_output Properties

| Property            | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                             |
| :------------------ | :-------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [enabled](#enabled) | `boolean` | Optional | cannot be null | [Config](config-properties-audit_log-properties-console_output-properties-enabled "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/audit_log/properties/console_output/properties/enabled") |
| [output](#output)   | `string`  | Optional | cannot be null | [Config](config-properties-audit_log-properties-console_output-properties-output "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/audit_log/properties/console_output/properties/output")   |

## enabled

`enabled` controls whether audit log output on the console is enabled or disabled.

`enabled`

* is optional

* cannot be null

### enabled Type

`boolean`

### enabled Default Value

The default value is:

```json
true
```

## output

`output` determines the output stream audit logs are sent to.

`output`

* is optional

* cannot be null

### output Type

`string`

### output Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value      | Explanation |    |    |
| :--------- | :---------- | :- | :- |
| `"stdout"` |             |
| `"stderr"` |             |

### output Default Value

The default value is:

```json
"stdout"
```
