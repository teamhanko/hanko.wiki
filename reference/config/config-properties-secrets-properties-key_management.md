## Version

`v3.2.2`


## key_management Type

`object` ([Details](config-properties-secrets-properties-key_management))

conditional

* if: [Untitled undefined type in Config](config-properties-secrets-properties-key_management-if "check type definition")

* then: [Untitled undefined type in Config](config-properties-secrets-properties-key_management-then "check type definition")

# key_management Properties

| Property          | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                       |
| :---------------- | :------- | :------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [type](#type)     | `string` | Required | cannot be null | [Config](config-properties-secrets-properties-key_management-properties-type "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/secrets/properties/key_management/properties/type")     |
| [key_id](#key_id) | `string` | Required | cannot be null | [Config](config-properties-secrets-properties-key_management-properties-key_id "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/secrets/properties/key_management/properties/key_id") |
| [region](#region) | `string` | Required | cannot be null | [Config](config-properties-secrets-properties-key_management-properties-region "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/secrets/properties/key_management/properties/region") |

## type

Type specifies the key management system to use. Supported values are 'local' (default) for local key storage
or 'aws_kms' for AWS Key Management Service.
When using 'aws_kms,' the AWS credentials must be set using the standard AWS credential chain (in order of precedence).

1. Environment variables (AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_SESSION_TOKEN)
2. Shared credentials file (\~/.aws/credentials)
3. Shared config file (\~/.aws/config)
4. IAM role for Amazon EC2 (via instance metadata service)
5. IAM role for Amazon ECS (via container credentials)
6. IAM role for Amazon EKS (via service account token)

`type`

* is required

* cannot be null

### type Type

`string`

### type Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value       | Explanation |    |    |
| :---------- | :---------- | :- | :- |
| `"local"`   |             |
| `"aws_kms"` |             |

## key_id

KeyID is the AWS KMS key identifier (ARN or alias) used for signing operations.
Required when Type is 'aws_kms'.

`key_id`

* is required

* cannot be null

### key_id Type

`string`

## region

Region is the AWS region where the KMS key is located.
Required when Type is 'aws_kms'.

`region`

* is required

* cannot be null

### region Type

`string`
