# items Properties

| Property              | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                   |
| :-------------------- | :------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [callback](#callback) | `string` | Optional | cannot be null | [Config](hanko-properties-webhooks-properties-hooks-hooks-properties-callback "https://github.com/teamhanko/hanko/backend/config/config#/properties/webhooks/properties/hooks/items/properties/callback") |
| [events](#events)     | `array`  | Optional | cannot be null | [Config](hanko-properties-webhooks-properties-hooks-hooks-properties-events "https://github.com/teamhanko/hanko/backend/config/config#/properties/webhooks/properties/hooks/items/properties/events")     |

## callback

`callback` specifies the URL to which the change data will be sent.

`callback`

* is optional

* Type: `string`

* cannot be null

## events

`events` is a list of events this hook listens for.

`events`

* is optional

* Type: `string[]` ([events](hanko-properties-webhooks-properties-hooks-hooks-properties-events-events))

* cannot be null
