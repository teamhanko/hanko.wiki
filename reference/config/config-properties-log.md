## Version

`v2.4.0`


## log Type

`object` ([log](config-properties-log))

# log Properties

| Property                                             | Type      | Required | Nullable       | Defined by                                                                                                                                                                           |
| :--------------------------------------------------- | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [log\_health\_and\_metrics](#log_health_and_metrics) | `boolean` | Required | cannot be null | [Config](config-properties-log-properties-log_health_and_metrics "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/log/properties/log_health_and_metrics") |

## log\_health\_and\_metrics

`log_health_and_metrics` determines whether requests of the `/health` and `/metrics` endpoints are logged.

`log_health_and_metrics`

* is required

* cannot be null

### log\_health\_and\_metrics Type

`boolean`

### log\_health\_and\_metrics Default Value

The default value is:

```json
true
```
