## Version

`v2.4.0`


## Config Type

`object` ([Config](config))

# Config Properties

| Property                                                                                     | Type      | Required | Nullable       | Defined by                                                                                                                                                                                   |
| :------------------------------------------------------------------------------------------- | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [account](#account)                                                                          | `object`  | Optional | cannot be null | [Config](config-properties-account "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/account")                                                                     |
| [audit\_log](#audit_log)                                                                     | `object`  | Optional | cannot be null | [Config](config-properties-audit_log "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/audit_log")                                                                 |
| [convert\_legacy\_config](#convert_legacy_config)                                            | `boolean` | Optional | cannot be null | [Config](config-properties-convert_legacy_config "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/convert_legacy_config")                                         |
| [convert\_legacy\_server\_side\_session\_config](#convert_legacy_server_side_session_config) | `boolean` | Optional | cannot be null | [Config](config-properties-convert_legacy_server_side_session_config "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/convert_legacy_server_side_session_config") |
| [database](#database)                                                                        | `object`  | Optional | cannot be null | [Config](config-properties-database "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/database")                                                                   |
| [debug](#debug)                                                                              | `boolean` | Optional | cannot be null | [Config](config-properties-debug "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/debug")                                                                         |
| [email](#email)                                                                              | `object`  | Optional | cannot be null | [Config](config-properties-email "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email")                                                                         |
| [email\_delivery](#email_delivery)                                                           | `object`  | Optional | cannot be null | [Config](config-properties-email_delivery "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/email_delivery")                                                       |
| [emails](#emails)                                                                            | `object`  | Optional | cannot be null | [Config](config-properties-emails "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/emails")                                                                       |
| [flow\_locker](#flow_locker)                                                                 | `object`  | Optional | cannot be null | [Config](config-properties-flow_locker "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/flow_locker")                                                             |
| [log](#log)                                                                                  | `object`  | Optional | cannot be null | [Config](config-properties-log "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/log")                                                                             |
| [mfa](#mfa)                                                                                  | `object`  | Optional | cannot be null | [Config](config-properties-mfa "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/mfa")                                                                             |
| [passcode](#passcode)                                                                        | `object`  | Optional | cannot be null | [Config](config-properties-passcode "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/passcode")                                                                   |
| [passkey](#passkey)                                                                          | `object`  | Optional | cannot be null | [Config](config-properties-passkey "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/passkey")                                                                     |
| [password](#password)                                                                        | `object`  | Optional | cannot be null | [Config](config-properties-password "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/password")                                                                   |
| [rate\_limiter](#rate_limiter)                                                               | `object`  | Optional | cannot be null | [Config](config-properties-rate_limiter "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/rate_limiter")                                                           |
| [saml](#saml)                                                                                | `object`  | Optional | cannot be null | [Config](config-properties-saml "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/saml")                                                                           |
| [secrets](#secrets)                                                                          | `object`  | Optional | cannot be null | [Config](config-properties-secrets "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/secrets")                                                                     |
| [security\_notifications](#security_notifications)                                           | `object`  | Optional | cannot be null | [Config](config-properties-security_notifications "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/security_notifications")                                       |
| [server](#server)                                                                            | `object`  | Optional | cannot be null | [Config](config-properties-server "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/server")                                                                       |
| [service](#service)                                                                          | `object`  | Optional | cannot be null | [Config](config-properties-service "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/service")                                                                     |
| [session](#session)                                                                          | `object`  | Optional | cannot be null | [Config](config-properties-session "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/session")                                                                     |
| [smtp](#smtp)                                                                                | `object`  | Optional | cannot be null | [Config](config-properties-smtp "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/smtp")                                                                           |
| [third\_party](#third_party)                                                                 | `object`  | Optional | cannot be null | [Config](config-properties-third_party "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/third_party")                                                             |
| [username](#username)                                                                        | `object`  | Optional | cannot be null | [Config](config-properties-username "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/username")                                                                   |
| [webauthn](#webauthn)                                                                        | `object`  | Optional | cannot be null | [Config](config-properties-webauthn "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/webauthn")                                                                   |
| [webhooks](#webhooks)                                                                        | `object`  | Optional | cannot be null | [Config](config-properties-webhooks "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/webhooks")                                                                   |
| [privacy](#privacy)                                                                          | `object`  | Optional | cannot be null | [Config](config-properties-privacy "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/privacy")                                                                     |

## account

`account` configures settings related to user accounts.

`account`

* is optional

* cannot be null

### account Type

`object` ([account](config-properties-account))

## audit\_log

`audit_log` configures output and storage modalities of audit logs.

`audit_log`

* is optional

* cannot be null

### audit\_log Type

`object` ([audit\_log](config-properties-audit_log))

## convert\_legacy\_config

`convert_legacy_config`, if set to `true`, automatically copies the set values of deprecated configuration
options, to new ones. If set to `false`, these values have to be set manually if non-default values should be
used.

`convert_legacy_config`

* is optional

* cannot be null

### convert\_legacy\_config Type

`boolean`

### convert\_legacy\_config Default Value

The default value is:

```json
false
```

## convert\_legacy\_server\_side\_session\_config

`covert_legacy_session_config`, if set to `true`, automatically copies the set of deprecated server-side session
configuration options to the new ones. If set to `false`, these values have to be set manually if non-default
values should be used.

`convert_legacy_server_side_session_config`

* is optional

* cannot be null

### convert\_legacy\_server\_side\_session\_config Type

`boolean`

### convert\_legacy\_server\_side\_session\_config Default Value

The default value is:

```json
true
```

## database

`database` configures database connection settings.

`database`

* is optional

* cannot be null

### database Type

`object` ([database](config-properties-database))

## debug

`debug`, if set to `true`, adds additional debugging information to flow API responses.

`debug`

* is optional

* cannot be null

### debug Type

`boolean`

### debug Default Value

The default value is:

```json
false
```

## email

`email` configures how email addresses of user accounts are acquired and used.

`email`

* is optional

* cannot be null

### email Type

`object` ([email](config-properties-email))

## email\_delivery

`email_delivery` configures how outgoing mails are delivered.

`email_delivery`

* is optional

* cannot be null

### email\_delivery Type

`object` ([email\_delivery](config-properties-email_delivery))

## emails

Deprecated. See child properties for suggested replacements.

`emails`

* is optional

* cannot be null

### emails Type

`object` ([emails](config-properties-emails))

## flow\_locker

`flow_locker` confgures flow locking

`flow_locker`

* is optional

* cannot be null

### flow\_locker Type

`object` ([Details](config-properties-flow_locker))

## log

`log` configures application logging.

`log`

* is optional

* cannot be null

### log Type

`object` ([log](config-properties-log))

## mfa

`mfa` configures how multi-factor-authentication behaves.

`mfa`

* is optional

* cannot be null

### mfa Type

`object` ([mfa](config-properties-mfa))

## passcode

Deprecated. See child properties for suggested replacements.

`passcode`

* is optional

* cannot be null

### passcode Type

`object` ([passcode](config-properties-passcode))

## passkey

`passkey` configures how passkeys  are acquired and used.

`passkey`

* is optional

* cannot be null

### passkey Type

`object` ([passkey](config-properties-passkey))

## password

`password` configures how passwords are acquired and used.

`password`

* is optional

* cannot be null

### password Type

`object` ([password](config-properties-password))

## rate\_limiter

`rate_limiter` configures rate limits for rate limited API operations and storage modalities for rate limit data.

`rate_limiter`

* is optional

* cannot be null

### rate\_limiter Type

`object` ([rate\_limiter](config-properties-rate_limiter))

## saml

`saml` configures modalities of SAML (Security Assertion Markup Language) SSO authentication and SAML identity
providers.

`saml`

* is optional

* cannot be null

### saml Type

`object` ([saml](config-properties-saml))

## secrets

`secrets` configures the keys used for cryptographically signing tokens issued by the API.

`secrets`

* is optional

* cannot be null

### secrets Type

`object` ([secrets](config-properties-secrets))

## security\_notifications

`security_notifications` configures security notifications for important security-related events.

`security_notifications`

* is optional

* cannot be null

### security\_notifications Type

`object` ([Details](config-properties-security_notifications))

## server

`server` configures address and CORS settings of the public and admin API.

`server`

* is optional

* cannot be null

### server Type

`object` ([server](config-properties-server))

## service

`service` configures general service information.

`service`

* is optional

* cannot be null

### service Type

`object` ([service](config-properties-service))

## session

`session` configures settings for session JWTs and Cookies issued by the API.

`session`

* is optional

* cannot be null

### session Type

`object` ([session](config-properties-session))

## smtp

Deprecated. Use `email_delivery.smtp` instead.

`smtp`

* is optional

* cannot be null

### smtp Type

`object` ([smtp](config-properties-smtp))

## third\_party

`third_party` configures the modalities of third party OAuth/OIDC based authentication and available identity
providers.

`third_party`

* is optional

* cannot be null

### third\_party Type

`object` ([third\_party](config-properties-third_party))

## username

`username` configures how usernames of user accounts are acquired and used.

`username`

* is optional

* cannot be null

### username Type

`object` ([username](config-properties-username))

## webauthn

`webauthn` configures general settings for communication with the WebAuthentication API.

`webauthn`

* is optional

* cannot be null

### webauthn Type

`object` ([webauthn](config-properties-webauthn))

## webhooks

`webhooks` configures HTTP-based callbacks for specific events occurring in the system.

`webhooks`

* is optional

* cannot be null

### webhooks Type

`object` ([webhooks](config-properties-webhooks))

## privacy

`privacy` configures privacy settings

`privacy`

* is optional

* cannot be null

### privacy Type

`object` ([privacy](config-properties-privacy))
