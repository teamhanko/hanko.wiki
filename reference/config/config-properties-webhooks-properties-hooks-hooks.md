## Version

`v2.2.0`


## items Type

`object` ([hooks](config-properties-webhooks-properties-hooks-hooks))

# items Properties

| Property              | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                       |
| :-------------------- | :------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [callback](#callback) | `string` | Optional | cannot be null | [Config](config-properties-webhooks-properties-hooks-hooks-properties-callback "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/webhooks/properties/hooks/items/properties/callback") |
| [events](#events)     | `array`  | Optional | cannot be null | [Config](config-properties-webhooks-properties-hooks-hooks-properties-events "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/webhooks/properties/hooks/items/properties/events")     |

## callback

`callback` specifies the URL to which the change data will be sent.

`callback`

* is optional

* cannot be null

### callback Type

`string`

## events

`events` is a list of events this hook listens for.

`events`

* is optional

* cannot be null

### events Type

`string[]` ([events](config-properties-webhooks-properties-hooks-hooks-properties-events-events))
