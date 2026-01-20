## Version

`v2.4.0`


## webhooks Type

`object` ([webhooks](config-properties-webhooks))

# webhooks Properties

| Property                                          | Type      | Required | Nullable       | Defined by                                                                                                                                                                                   |
| :------------------------------------------------ | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [allow\_time\_expiration](#allow_time_expiration) | `boolean` | Optional | cannot be null | [Config](config-properties-webhooks-properties-allow_time_expiration "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/webhooks/properties/allow_time_expiration") |
| [enabled](#enabled)                               | `boolean` | Optional | cannot be null | [Config](config-properties-webhooks-properties-enabled "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/webhooks/properties/enabled")                             |
| [hooks](#hooks)                                   | `array`   | Optional | cannot be null | [Config](config-properties-webhooks-properties-hooks "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/webhooks/properties/hooks")                                 |

## allow\_time\_expiration

`allow_time_expiration` determines whether webhooks are disabled when unused for 30 days
(only for database webhooks).

`allow_time_expiration`

* is optional

* cannot be null

### allow\_time\_expiration Type

`boolean`

### allow\_time\_expiration Default Value

The default value is:

```json
false
```

## enabled

`enabled` enables the webhook feature.

`enabled`

* is optional

* cannot be null

### enabled Type

`boolean`

### enabled Default Value

The default value is:

```json
false
```

## hooks

`hooks` is a list of Webhook configurations.

When using environment variables the value for the `WEBHOOKS_HOOKS` key must be specified in the following
format:
`{"callback":"http://app.com/usercb","events":["user"]};{"callback":"http://app.com/emailcb","events":["email.send"]}`

`hooks`

* is optional

* cannot be null

### hooks Type

`object[]` ([hooks](config-properties-webhooks-properties-hooks-hooks))
