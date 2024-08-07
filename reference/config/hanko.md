# Config Properties

| Property                                          | Type      | Required | Nullable       | Defined by                                                                                                                                       |
| :------------------------------------------------ | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------- |
| [account](#account)                               | `object`  | Optional | cannot be null | [Config](hanko-properties-account "https://github.com/teamhanko/hanko/backend/config/config#/properties/account")                             |
| [audit\_log](#audit_log)                          | `object`  | Optional | cannot be null | [Config](hanko-properties-audit_log "https://github.com/teamhanko/hanko/backend/config/config#/properties/audit_log")                         |
| [convert\_legacy\_config](#convert_legacy_config) | `boolean` | Optional | cannot be null | [Config](hanko-properties-convert_legacy_config "https://github.com/teamhanko/hanko/backend/config/config#/properties/convert_legacy_config") |
| [database](#database)                             | `object`  | Optional | cannot be null | [Config](hanko-properties-database "https://github.com/teamhanko/hanko/backend/config/config#/properties/database")                           |
| [debug](#debug)                                   | `boolean` | Optional | cannot be null | [Config](hanko-properties-debug "https://github.com/teamhanko/hanko/backend/config/config#/properties/debug")                                 |
| [email](#email)                                   | `object`  | Optional | cannot be null | [Config](hanko-properties-email "https://github.com/teamhanko/hanko/backend/config/config#/properties/email")                                 |
| [email\_delivery](#email_delivery)                | `object`  | Optional | cannot be null | [Config](hanko-properties-email_delivery "https://github.com/teamhanko/hanko/backend/config/config#/properties/email_delivery")               |
| [emails](#emails)                                 | `object`  | Optional | cannot be null | [Config](hanko-properties-emails "https://github.com/teamhanko/hanko/backend/config/config#/properties/emails")                               |
| [log](#log)                                       | `object`  | Optional | cannot be null | [Config](hanko-properties-log "https://github.com/teamhanko/hanko/backend/config/config#/properties/log")                                     |
| [passcode](#passcode)                             | `object`  | Optional | cannot be null | [Config](hanko-properties-passcode "https://github.com/teamhanko/hanko/backend/config/config#/properties/passcode")                           |
| [passkey](#passkey)                               | `object`  | Optional | cannot be null | [Config](hanko-properties-passkey "https://github.com/teamhanko/hanko/backend/config/config#/properties/passkey")                             |
| [password](#password)                             | `object`  | Optional | cannot be null | [Config](hanko-properties-password "https://github.com/teamhanko/hanko/backend/config/config#/properties/password")                           |
| [rate\_limiter](#rate_limiter)                    | `object`  | Optional | cannot be null | [Config](hanko-properties-rate_limiter "https://github.com/teamhanko/hanko/backend/config/config#/properties/rate_limiter")                   |
| [saml](#saml)                                     | `object`  | Optional | cannot be null | [Config](hanko-properties-saml "https://github.com/teamhanko/hanko/backend/config/config#/properties/saml")                                   |
| [secrets](#secrets)                               | `object`  | Optional | cannot be null | [Config](hanko-properties-secrets "https://github.com/teamhanko/hanko/backend/config/config#/properties/secrets")                             |
| [server](#server)                                 | `object`  | Optional | cannot be null | [Config](hanko-properties-server "https://github.com/teamhanko/hanko/backend/config/config#/properties/server")                               |
| [service](#service)                               | `object`  | Optional | cannot be null | [Config](hanko-properties-service "https://github.com/teamhanko/hanko/backend/config/config#/properties/service")                             |
| [session](#session)                               | `object`  | Optional | cannot be null | [Config](hanko-properties-session "https://github.com/teamhanko/hanko/backend/config/config#/properties/session")                             |
| [smtp](#smtp)                                     | `object`  | Optional | cannot be null | [Config](hanko-properties-smtp "https://github.com/teamhanko/hanko/backend/config/config#/properties/smtp")                                   |
| [third\_party](#third_party)                      | `object`  | Optional | cannot be null | [Config](hanko-properties-third_party "https://github.com/teamhanko/hanko/backend/config/config#/properties/third_party")                     |
| [username](#username)                             | `object`  | Optional | cannot be null | [Config](hanko-properties-username "https://github.com/teamhanko/hanko/backend/config/config#/properties/username")                           |
| [webauthn](#webauthn)                             | `object`  | Optional | cannot be null | [Config](hanko-properties-webauthn "https://github.com/teamhanko/hanko/backend/config/config#/properties/webauthn")                           |
| [webhooks](#webhooks)                             | `object`  | Optional | cannot be null | [Config](hanko-properties-webhooks "https://github.com/teamhanko/hanko/backend/config/config#/properties/webhooks")                           |

## account

`account` configures settings related to user accounts.

`account`

* is optional

* Type: `object` ([account](hanko-properties-account))

* cannot be null

## audit\_log

`audit_log` configures output and storage modalities of audit logs.

`audit_log`

* is optional

* Type: `object` ([audit\_log](hanko-properties-audit_log))

* cannot be null

## convert\_legacy\_config

`convert_legacy_config`, if set to `true`, automatically copies the set values of deprecated configuration
options, to new ones. If set to `false`, these values have to be set manually if non-default values should be
used.

`convert_legacy_config`

* is optional

* Type: `boolean`

* cannot be null

## database

`database` configures database connection settings.

`database`

* is optional

* Type: `object` ([database](hanko-properties-database))

* cannot be null

## debug

`debug`, if set to `true`, adds additional debugging information to flow API responses.

`debug`

* is optional

* Type: `boolean`

* cannot be null

## email

`email` configures how email addresses of user accounts are acquired and used.

`email`

* is optional

* Type: `object` ([email](hanko-properties-email))

* cannot be null

## email\_delivery

`email_delivery` configures how outgoing mails are delivered.

`email_delivery`

* is optional

* Type: `object` ([email\_delivery](hanko-properties-email_delivery))

* cannot be null

## emails

Deprecated. See child properties for suggested replacements.

`emails`

* is optional

* Type: `object` ([emails](hanko-properties-emails))

* cannot be null

## log

`log` configures application logging.

`log`

* is optional

* Type: `object` ([log](hanko-properties-log))

* cannot be null

## passcode

Deprecated. See child properties for suggested replacements.

`passcode`

* is optional

* Type: `object` ([passcode](hanko-properties-passcode))

* cannot be null

## passkey

`passkey` configures how passkeys  are acquired and used.

`passkey`

* is optional

* Type: `object` ([passkey](hanko-properties-passkey))

* cannot be null

## password

`password` configures how passwords are acquired and used.

`password`

* is optional

* Type: `object` ([password](hanko-properties-password))

* cannot be null

## rate\_limiter

`rate_limiter` configures rate limits for rate limited API operations and storage modalities for rate limit data.

`rate_limiter`

* is optional

* Type: `object` ([rate\_limiter](hanko-properties-rate_limiter))

* cannot be null

## saml

`saml` configures modalities of SAML (Security Assertion Markup Language) SSO authentication and SAML identity
providers.

`saml`

* is optional

* Type: `object` ([saml](hanko-properties-saml))

* cannot be null

## secrets

`secrets` configures the keys used for cryptographically signing tokens issued by the API.

`secrets`

* is optional

* Type: `object` ([secrets](hanko-properties-secrets))

* cannot be null

## server

`server` configures address and CORS settings of the public and admin API.

`server`

* is optional

* Type: `object` ([server](hanko-properties-server))

* cannot be null

## service

`service` configures general service information.

`service`

* is optional

* Type: `object` ([service](hanko-properties-service))

* cannot be null

## session

`session` configures settings for session JWTs and Cookies issued by the API.

`session`

* is optional

* Type: `object` ([session](hanko-properties-session))

* cannot be null

## smtp

Deprecated. Use `email_delivery.smtp` instead.

`smtp`

* is optional

* Type: `object` ([smtp](hanko-properties-smtp))

* cannot be null

## third\_party

`third_party` configures the modalities of third party OAuth/OIDC based authentication and available identity
providers.

`third_party`

* is optional

* Type: `object` ([third\_party](hanko-properties-third_party))

* cannot be null

## username

`username` configures how usernames of user accounts are acquired and used.

`username`

* is optional

* Type: `object` ([username](hanko-properties-username))

* cannot be null

## webauthn

`webauthn` configures general settings for communication with the WebAuthentication API.

`webauthn`

* is optional

* Type: `object` ([webauthn](hanko-properties-webauthn))

* cannot be null

## webhooks

`webhooks` configures HTTP-based callbacks for specific events occurring in the system.

`webhooks`

* is optional

* Type: `object` ([webhooks](hanko-properties-webhooks))

* cannot be null
