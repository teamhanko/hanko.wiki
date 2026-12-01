## Version

`v3.2.1`


## if Type

unknown

# if Properties

| Property                | Type          | Required | Nullable       | Defined by                                                                                                                                                                                         |
| :---------------------- | :------------ | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [extractor](#extractor) | Not specified | Required | cannot be null | [Config](config-properties-server-properties-ip-if-properties-extractor "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/server/properties/ip/if/properties/extractor") |

## extractor



`extractor`

* is required

* cannot be null

### extractor Type

unknown

### extractor Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value               | Explanation |    |    |
| :------------------ | :---------- | :- | :- |
| `"x_forwarded_for"` |             |
| `"x_real_ip"`       |             |
