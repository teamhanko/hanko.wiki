## Version

`v3.2.0`


## additionalProperties Type

`object` ([Details](config-properties-custom_claims-properties-definitions-additionalproperties))

# additionalProperties Properties

| Property                    | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                                                                 |
| :-------------------------- | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [type](#type)               | `string` | Required | cannot be null | [Config](config-properties-custom_claims-properties-definitions-additionalproperties-properties-type "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/custom_claims/properties/definitions/additionalProperties/properties/type")               |
| [description](#description) | `string` | Optional | cannot be null | [Config](config-properties-custom_claims-properties-definitions-additionalproperties-properties-description "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/custom_claims/properties/definitions/additionalProperties/properties/description") |

## type

`type` declares how a mapped connection attribute value is coerced before storage.

Deliberately scalar/list-of-scalar only, no nested/object type: SAML attributes are
structurally flat (a single value or a list of values, never nested), and matching that
on the OIDC side keeps one claim shape across both connection types. An OIDC provider
claim that resolves to a JSON object or an array of objects is treated the same as any
other coercion failure (logged and skipped, never fails the login) rather than stored
as-is - see CustomClaimMapping's doc comment for how a nested OIDC claim can still supply
one of these flat values via a gjson path.

`type`

* is required

* cannot be null

### type Type

`string`

### type Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value           | Explanation |    |    |
| :-------------- | :---------- | :- | :- |
| `"string"`      |             |
| `"number"`      |             |
| `"boolean"`     |             |
| `"string_list"` |             |

### type Default Value

The default value is:

```json
"string"
```

## description

`description` is a human-readable note about the claim's meaning, for admin UIs/docs.

`description`

* is optional

* cannot be null

### description Type

`string`
