## Version

`v3.0.5`


## management Type

`object` ([management](config-properties-server-properties-management))

# management Properties

| Property            | Type     | Required | Nullable       | Defined by                                                                                                                                                                                               |
| :------------------ | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [address](#address) | `string` | Optional | cannot be null | [Config](config-properties-server-properties-management-properties-address "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/server/properties/management/properties/address") |

## address

`address` is the address of the server to listen on in the form of host:port.

See [net.Dial](https://pkg.go.dev/net#Dial) for details of the address format.

`address`

* is optional

* cannot be null

### address Type

`string`
