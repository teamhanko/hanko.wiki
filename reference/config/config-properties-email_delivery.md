## Version

`v2.2.0`


## email\_delivery Type

`object` ([email\_delivery](config-properties-email_delivery))

# email\_delivery Properties

| Property                       | Type      | Required | Nullable       | Defined by                                                                                                                                                                             |
| :----------------------------- | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [enabled](#enabled)            | `boolean` | Optional | cannot be null | [Config](config-properties-email_delivery-properties-enabled "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email_delivery/properties/enabled")           |
| [from\_address](#from_address) | `string`  | Optional | cannot be null | [Config](config-properties-email_delivery-properties-from_address "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email_delivery/properties/from_address") |
| [from\_name](#from_name)       | `string`  | Optional | cannot be null | [Config](config-properties-email_delivery-properties-from_name "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email_delivery/properties/from_name")       |
| [smtp](#smtp)                  | `object`  | Optional | cannot be null | [Config](config-properties-email_delivery-properties-smtp "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email_delivery/properties/smtp")                 |

## enabled

`enabled` determines whether the API delivers emails.
Disable if you want to send the emails yourself. To do so you must subscribe to the `email.create` webhook event.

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

## from\_address

`from_address` configures the sender address of emails sent to users.

`from_address`

* is optional

* cannot be null

### from\_address Type

`string`

### from\_address Default Value

The default value is:

```json
"noreply@hanko.io"
```

## from\_name

`from_name` configures the sender name of emails sent to users.

`from_name`

* is optional

* cannot be null

### from\_name Type

`string`

### from\_name Default Value

The default value is:

```json
"Hanko"
```

## smtp

`SMTP` contains the SMTP server settings for sending mails.

`smtp`

* is optional

* cannot be null

### smtp Type

`object` ([smtp](config-properties-email_delivery-properties-smtp))
