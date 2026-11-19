## Version

`v3.2.0`


## options Type

`object` ([options](config-properties-saml-properties-options))

# options Properties

| Property                                                | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                         |
| :------------------------------------------------------ | :-------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [sign_authn_requests](#sign_authn_requests)             | `boolean` | Required | cannot be null | [Config](config-properties-saml-properties-options-properties-sign_authn_requests "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/options/properties/sign_authn_requests")             |
| [force_login](#force_login)                             | `boolean` | Required | cannot be null | [Config](config-properties-saml-properties-options-properties-force_login "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/options/properties/force_login")                             |
| [validate_encryption_cert](#validate_encryption_cert)   | `boolean` | Required | cannot be null | [Config](config-properties-saml-properties-options-properties-validate_encryption_cert "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/options/properties/validate_encryption_cert")   |
| [skip_signature_validation](#skip_signature_validation) | `boolean` | Required | cannot be null | [Config](config-properties-saml-properties-options-properties-skip_signature_validation "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/options/properties/skip_signature_validation") |
| [allow_missing_attributes](#allow_missing_attributes)   | `boolean` | Required | cannot be null | [Config](config-properties-saml-properties-options-properties-allow_missing_attributes "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/saml/properties/options/properties/allow_missing_attributes")   |

## sign_authn_requests

`sign_authn_requests` determines whether initial requests should be signed.

`sign_authn_requests`

* is required

* cannot be null

### sign_authn_requests Type

`boolean`

### sign_authn_requests Default Value

The default value is:

```json
true
```

## force_login

`force_login` forces the IdP to always show a login (even if there is an active session with the IdP).

`force_login`

* is required

* cannot be null

### force_login Type

`boolean`

### force_login Default Value

The default value is:

```json
false
```

## validate_encryption_cert

`validate_encryption_cert` determines whether the certificate used for the encryption of the IdP responses should
be checked for validity.

`validate_encryption_cert`

* is required

* cannot be null

### validate_encryption_cert Type

`boolean`

### validate_encryption_cert Default Value

The default value is:

```json
true
```

## skip_signature_validation

`skip_signature_validation` determines whether the validity check of an IdP response's signature
should be skipped.

`skip_signature_validation`

* is required

* cannot be null

### skip_signature_validation Type

`boolean`

### skip_signature_validation Default Value

The default value is:

```json
false
```

## allow_missing_attributes

`allow_missing_attributes` determines whether missing attributes are allowed (e.g. the IdP specifies a phone
attribute in the metadata but does not send it with a SAML Assertion Response).

`allow_missing_attributes`

* is required

* cannot be null

### allow_missing_attributes Type

`boolean`

### allow_missing_attributes Default Value

The default value is:

```json
false
```
