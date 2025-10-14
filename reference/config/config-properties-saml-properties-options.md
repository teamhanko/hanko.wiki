## Version

`v2.2.0`


## options Type

`object` ([options](config-properties-saml-properties-options))

# options Properties

| Property                                                  | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                         |
| :-------------------------------------------------------- | :-------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [sign\_authn\_requests](#sign_authn_requests)             | `boolean` | Optional | cannot be null | [Config](config-properties-saml-properties-options-properties-sign_authn_requests "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/saml/properties/options/properties/sign_authn_requests")             |
| [force\_login](#force_login)                              | `boolean` | Optional | cannot be null | [Config](config-properties-saml-properties-options-properties-force_login "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/saml/properties/options/properties/force_login")                             |
| [validate\_encryption\_cert](#validate_encryption_cert)   | `boolean` | Optional | cannot be null | [Config](config-properties-saml-properties-options-properties-validate_encryption_cert "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/saml/properties/options/properties/validate_encryption_cert")   |
| [skip\_signature\_validation](#skip_signature_validation) | `boolean` | Optional | cannot be null | [Config](config-properties-saml-properties-options-properties-skip_signature_validation "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/saml/properties/options/properties/skip_signature_validation") |
| [allow\_missing\_attributes](#allow_missing_attributes)   | `boolean` | Optional | cannot be null | [Config](config-properties-saml-properties-options-properties-allow_missing_attributes "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/saml/properties/options/properties/allow_missing_attributes")   |

## sign\_authn\_requests

`sign_authn_requests` determines whether initial requests should be signed.

`sign_authn_requests`

* is optional

* cannot be null

### sign\_authn\_requests Type

`boolean`

### sign\_authn\_requests Default Value

The default value is:

```json
true
```

## force\_login

`force_login` forces the IdP to always show a login (even if there is an active session with the IdP).

`force_login`

* is optional

* cannot be null

### force\_login Type

`boolean`

### force\_login Default Value

The default value is:

```json
false
```

## validate\_encryption\_cert

`validate_encryption_cert` determines whether the certificate used for the encryption of the IdP responses should
be checked for validity.

`validate_encryption_cert`

* is optional

* cannot be null

### validate\_encryption\_cert Type

`boolean`

### validate\_encryption\_cert Default Value

The default value is:

```json
true
```

## skip\_signature\_validation

`skip_signature_validation` determines whether the validity check of an IdP response's signature
should be skipped.

`skip_signature_validation`

* is optional

* cannot be null

### skip\_signature\_validation Type

`boolean`

### skip\_signature\_validation Default Value

The default value is:

```json
false
```

## allow\_missing\_attributes

`allow_missing_attributes` determines whether missing attributes are allowed (e.g. the IdP specifies a phone
attribute in the metadata but does not send it with a SAML Assertion Response).

`allow_missing_attributes`

* is optional

* cannot be null

### allow\_missing\_attributes Type

`boolean`

### allow\_missing\_attributes Default Value

The default value is:

```json
false
```
