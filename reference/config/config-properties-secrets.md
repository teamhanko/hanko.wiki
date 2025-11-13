## Version

`v2.2.1`


## secrets Type

`object` ([secrets](config-properties-secrets))

# secrets Properties

| Property      | Type    | Required | Nullable       | Defined by                                                                                                                                               |
| :------------ | :------ | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [keys](#keys) | `array` | Optional | cannot be null | [Config](config-properties-secrets-properties-keys "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/secrets/properties/keys") |

## keys

`keys` are used to en- and decrypt the JWKs which get used to sign the JWTs issued by the API.
For every key a JWK is generated, encrypted with the key and persisted in the database.

You can use this list for key rotation: add a new key to the beginning of the list and the corresponding
JWK will then be used for signing JWTs. All tokens signed with the previous JWK(s) will still
be valid until they expire. Removing a key from the list does not remove the corresponding
database record. If you remove a key, you also have to remove the database record, otherwise
application startup will fail.

`keys`

* is optional

* cannot be null

### keys Type

`string[]` ([keys](config-properties-secrets-properties-keys-keys))

### keys Constraints

**minimum number of items**: the minimum number of items for this array is: `1`
