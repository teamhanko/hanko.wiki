## Version

`v3.2.2`


## Config Type

`object` ([Config](config))

# Config Properties

| Property                                          | Type      | Required | Nullable       | Defined by                                                                                                                                             |
| :------------------------------------------------ | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------- |
| [audit_log](#audit_log)                           | `object`  | Optional | cannot be null | [Config](config-properties-audit_log "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/audit_log")                           |
| [database](#database)                             | `object`  | Optional | cannot be null | [Config](config-properties-database "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/database")                             |
| [debug](#debug)                                   | `boolean` | Optional | cannot be null | [Config](config-properties-debug "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/debug")                                   |
| [flow_locker](#flow_locker)                       | `object`  | Optional | cannot be null | [Config](config-properties-flow_locker "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/flow_locker")                       |
| [log](#log)                                       | `object`  | Optional | cannot be null | [Config](config-properties-log "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/log")                                       |
| [multi_tenancy](#multi_tenancy)                   | `object`  | Optional | cannot be null | [Config](config-properties-multi_tenancy "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/multi_tenancy")                   |
| [rate_limiter](#rate_limiter)                     | `object`  | Optional | cannot be null | [Config](config-properties-rate_limiter "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/rate_limiter")                     |
| [server](#server)                                 | `object`  | Optional | cannot be null | [Config](config-properties-server "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/server")                                 |
| [default_email_delivery](#default_email_delivery) | `object`  | Optional | cannot be null | [Config](config-properties-default_email_delivery "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/default_email_delivery") |
| [secret_keys](#secret_keys)                       | `array`   | Optional | cannot be null | [Config](config-properties-secret_keys "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/secret_keys")                       |
| [account](#account)                               | `object`  | Required | cannot be null | [Config](config-properties-account "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/account")                               |
| [email](#email)                                   | `object`  | Required | cannot be null | [Config](config-properties-email "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/email")                                   |
| [email_delivery](#email_delivery)                 | `object`  | Required | cannot be null | [Config](config-properties-email_delivery "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/email_delivery")                 |
| [mfa](#mfa)                                       | `object`  | Required | cannot be null | [Config](config-properties-mfa "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/mfa")                                       |
| [passkey](#passkey)                               | `object`  | Required | cannot be null | [Config](config-properties-passkey "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/passkey")                               |
| [password](#password)                             | `object`  | Required | cannot be null | [Config](config-properties-password "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/password")                             |
| [saml](#saml)                                     | `object`  | Required | cannot be null | [Config](config-properties-saml "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml")                                     |
| [secrets](#secrets)                               | `object`  | Required | cannot be null | [Config](config-properties-secrets "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/secrets")                               |
| [security_notifications](#security_notifications) | `object`  | Required | cannot be null | [Config](config-properties-security_notifications "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/security_notifications") |
| [cors](#cors)                                     | `object`  | Required | cannot be null | [Config](config-properties-cors "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/cors")                                     |
| [custom_claims](#custom_claims)                   | `object`  | Required | cannot be null | [Config](config-properties-custom_claims "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/custom_claims")                   |
| [service](#service)                               | `object`  | Required | cannot be null | [Config](config-properties-service "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/service")                               |
| [session](#session)                               | `object`  | Required | cannot be null | [Config](config-properties-session "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/session")                               |
| [third_party](#third_party)                       | `object`  | Required | cannot be null | [Config](config-properties-third_party "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/third_party")                       |
| [username](#username)                             | `object`  | Required | cannot be null | [Config](config-properties-username "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/username")                             |
| [webauthn](#webauthn)                             | `object`  | Required | cannot be null | [Config](config-properties-webauthn "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/webauthn")                             |
| [webhooks](#webhooks)                             | `object`  | Required | cannot be null | [Config](config-properties-webhooks "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/webhooks")                             |
| [privacy](#privacy)                               | `object`  | Required | cannot be null | [Config](config-properties-privacy "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/privacy")                               |

## audit_log

`audit_log` configures output and storage modalities of audit logs.

`audit_log`

* is optional

* cannot be null

### audit_log Type

`object` ([audit_log](config-properties-audit_log))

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

```yaml
false
```

## flow_locker

`flow_locker` confgures flow locking

`flow_locker`

* is optional

* cannot be null

### flow_locker Type

`object` ([Details](config-properties-flow_locker))

## log

`log` configures application logging.

`log`

* is optional

* cannot be null

### log Type

`object` ([log](config-properties-log))

## multi_tenancy

MultiTenancy determines if the system supports multiple tenants, enabling tenant-specific configurations and isolation.

`multi_tenancy`

* is optional

* cannot be null

### multi_tenancy Type

`object` ([Details](config-properties-multi_tenancy))

## rate_limiter

`rate_limiter` configures rate limits for rate limited API operations and storage modalities for rate limit data.

`rate_limiter`

* is optional

* cannot be null

### rate_limiter Type

`object` ([rate_limiter](config-properties-rate_limiter))

## server

`server` configures address settings of the public and admin API.

`server`

* is optional

* cannot be null

### server Type

`object` ([server](config-properties-server))

## default_email_delivery

`default_email_delivery` configures how outgoing mails are delivered by default, when no `email_delivery` is configured as TenantConfig.

`default_email_delivery`

* is optional

* cannot be null

### default_email_delivery Type

`object` ([default_email_delivery](config-properties-default_email_delivery))

## secret_keys

You can use this list for key rotation: add a new key to the beginning of the list and the corresponding
JWK will then be used for signing JWTs. All tokens signed with the previous JWK(s) will still
be valid until they expire. Removing a key from the list does not remove the corresponding
database record. If you remove a key, you also have to remove the database record, otherwise
application startup will fail.

`secret_keys`

* is optional

* cannot be null

### secret_keys Type

`string[]`

## account

`account` configures settings related to user accounts.

`account`

* is required

* cannot be null

### account Type

`object` ([account](config-properties-account))

## email

`email` configures how email addresses of user accounts are acquired and used.

`email`

* is required

* cannot be null

### email Type

`object` ([email](config-properties-email))

## email_delivery

`email_delivery` configures how outgoing mails are delivered.

`email_delivery`

* is required

* cannot be null

### email_delivery Type

`object` ([email_delivery](config-properties-email_delivery))

## mfa

`mfa` configures how multi-factor-authentication behaves.

`mfa`

* is required

* cannot be null

### mfa Type

`object` ([mfa](config-properties-mfa))

## passkey

`passkey` configures how passkeys are acquired and used.

`passkey`

* is required

* cannot be null

### passkey Type

`object` ([passkey](config-properties-passkey))

## password

`password` configures how passwords are acquired and used.

`password`

* is required

* cannot be null

### password Type

`object` ([password](config-properties-password))

## saml

`saml` configures modalities of SAML (Security Assertion Markup Language) SSO authentication and SAML identity
providers.

`saml`

* is required

* cannot be null

### saml Type

`object` ([saml](config-properties-saml))

## secrets

`secrets` configures the keys used for cryptographically signing tokens issued by the API.

`secrets`

* is required

* cannot be null

### secrets Type

`object` ([secrets](config-properties-secrets))

conditional

* if: [Untitled undefined type in Config](config-properties-secrets-if "check type definition")

* then: [Untitled undefined type in Config](config-properties-secrets-then "check type definition")

## security_notifications

`security_notifications` configures security notifications for important security-related events.

`security_notifications`

* is required

* cannot be null

### security_notifications Type

`object` ([Details](config-properties-security_notifications))

## cors

`cors` configures Cross-Origin Resource Sharing settings for this tenant.

`cors`

* is required

* cannot be null

### cors Type

`object` ([cors](config-properties-cors))

## custom_claims

`custom_claims` declares the tenant-wide set of custom claims that SAML/OIDC connections
may map their own attributes/claims onto.

`custom_claims`

* is required

* cannot be null

### custom_claims Type

`object` ([custom_claims](config-properties-custom_claims))

## service

`service` configures general service information.

`service`

* is required

* cannot be null

### service Type

`object` ([service](config-properties-service))

## session

`session` configures settings for session JWTs and Cookies issued by the API.

`session`

* is required

* cannot be null

### session Type

`object` ([session](config-properties-session))

## third_party

`third_party` configures the modalities of third party OAuth/OIDC based authentication and available identity
providers.

`third_party`

* is required

* cannot be null

### third_party Type

`object` ([third_party](config-properties-third_party))

conditional

* if: [Untitled undefined type in Config](config-properties-third_party-if "check type definition")

* then: [Untitled undefined type in Config](config-properties-third_party-then "check type definition")

* else: [Untitled undefined type in Config](config-properties-third_party-else "check type definition")

## username

`username` configures how usernames of user accounts are acquired and used.

`username`

* is required

* cannot be null

### username Type

`object` ([username](config-properties-username))

## webauthn

`webauthn` configures general settings for communication with the WebAuthentication API.

`webauthn`

* is required

* cannot be null

### webauthn Type

`object` ([webauthn](config-properties-webauthn))

## webhooks

`webhooks` configures HTTP-based callbacks for specific events occurring in the system.

`webhooks`

* is required

* cannot be null

### webhooks Type

`object` ([webhooks](config-properties-webhooks))

## privacy

`privacy` configures privacy settings

`privacy`

* is required

* cannot be null

### privacy Type

`object` ([privacy](config-properties-privacy))
