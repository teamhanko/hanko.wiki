# email\_delivery Properties

| Property                       | Type      | Required | Nullable       | Defined by                                                                                                                                                                         |
| :----------------------------- | :-------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [enabled](#enabled)            | `boolean` | Optional | cannot be null | [Config](hanko-properties-email_delivery-properties-enabled "https://github.com/teamhanko/hanko/backend/config/config#/properties/email_delivery/properties/enabled")           |
| [from\_address](#from_address) | `string`  | Optional | cannot be null | [Config](hanko-properties-email_delivery-properties-from_address "https://github.com/teamhanko/hanko/backend/config/config#/properties/email_delivery/properties/from_address") |
| [from\_name](#from_name)       | `string`  | Optional | cannot be null | [Config](hanko-properties-email_delivery-properties-from_name "https://github.com/teamhanko/hanko/backend/config/config#/properties/email_delivery/properties/from_name")       |
| [smtp](#smtp)                  | `object`  | Optional | cannot be null | [Config](hanko-properties-email_delivery-properties-smtp "https://github.com/teamhanko/hanko/backend/config/config#/properties/email_delivery/properties/smtp")                 |

## enabled

`enabled` determines whether the API delivers emails.
Disable if you want to send the emails yourself. To do so you must subscribe to the `email.create` webhook event.

`enabled`

* is optional

* Type: `boolean`

* cannot be null

### enabled Default Value

The default value is:

```json
true
```

## from\_address

`from_address` configures the sender address of emails sent to users.

`from_address`

* is optional

* Type: `string`

* cannot be null

### from\_address Default Value

The default value is:

```json
"noreply@hanko.io"
```

## from\_name

`from_name` configures the sender name of emails sent to users.

`from_name`

* is optional

* Type: `string`

* cannot be null

### from\_name Default Value

The default value is:

```json
"Hanko"
```

## smtp

`SMTP` contains the SMTP server settings for sending mails.

`smtp`

* is optional

* Type: `object` ([smtp](hanko-properties-email_delivery-properties-smtp))

* cannot be null
