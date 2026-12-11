## Version

`v3.2.2`


## secrets Type

`object` ([secrets](config-properties-secrets))

conditional

* if: [Untitled undefined type in Config](config-properties-secrets-if "check type definition")

* then: [Untitled undefined type in Config](config-properties-secrets-then "check type definition")

# secrets Properties

| Property                          | Type     | Required | Nullable       | Defined by                                                                                                                                                                   |
| :-------------------------------- | :------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [key_management](#key_management) | `object` | Required | cannot be null | [Config](config-properties-secrets-properties-key_management "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/secrets/properties/key_management") |
| [keys](#keys)                     | `array`  | Required | cannot be null | [Config](config-properties-secrets-properties-keys "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/secrets/properties/keys")                     |

## key_management

KeyManagement configures the key management system used for signing JWTs.
Supports 'local' (default) which uses the keys defined in the 'keys' field to encrypt a newly generated private
RSA key in the database, or 'aws_kms' which uses AWS Key Management Service for key signatures.

`key_management`

* is required

* cannot be null

### key_management Type

`object` ([Details](config-properties-secrets-properties-key_management))

conditional

* if: [Untitled undefined type in Config](config-properties-secrets-properties-key_management-if "check type definition")

* then: [Untitled undefined type in Config](config-properties-secrets-properties-key_management-then "check type definition")

## keys

`keys` are used to en- and decrypt the JWKs which get used to sign the JWTs issued by the API.
For every key a JWK is generated, encrypted with the key and persisted in the database.

You can use this list for key rotation: add a new key to the beginning of the list and the corresponding
JWK will then be used for signing JWTs. All tokens signed with the previous JWK(s) will still
be valid until they expire. Removing a key from the list does not remove the corresponding
database record. If you remove a key, you also have to remove the database record, otherwise
application startup will fail.
Deprecated: use top level "SecretKeys" instead

`keys`

* is required

* cannot be null

### keys Type

`string[]` ([keys](config-properties-secrets-properties-keys-keys))
