## Version

`v3.0.2`


## items Type

`object` ([hooks](config-properties-webhooks-properties-hooks-hooks))

# items Properties

| Property              | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                       |
| :-------------------- | :------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [callback](#callback) | `string` | Required | cannot be null | [Config](config-properties-webhooks-properties-hooks-hooks-properties-callback "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/webhooks/properties/hooks/items/properties/callback") |
| [events](#events)     | `array`  | Required | cannot be null | [Config](config-properties-webhooks-properties-hooks-hooks-properties-events "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/webhooks/properties/hooks/items/properties/events")     |

## callback

`callback` specifies the URL to which the change data will be sent.

`callback`

* is required

* cannot be null

### callback Type

`string`

## events

`events` is a list of events this hook listens for.

`events`

* is required

* cannot be null

### events Type

`string[]` ([events](config-properties-webhooks-properties-hooks-hooks-properties-events-events))
