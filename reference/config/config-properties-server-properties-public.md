## Version

`v2.5.0`


## public Type

`object` ([public](config-properties-server-properties-public))

# public Properties

| Property            | Type     | Required | Nullable       | Defined by                                                                                                                                                                                       |
| :------------------ | :------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [address](#address) | `string` | Optional | cannot be null | [Config](config-properties-server-properties-public-properties-address "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/server/properties/public/properties/address") |
| [cors](#cors)       | `object` | Optional | cannot be null | [Config](config-properties-server-properties-public-properties-cors "https://github.com/teamhanko/hanko/backend/v2/config/config#/properties/server/properties/public/properties/cors")       |

## address

`address` is the address of the server to listen on in the form of host:port.

See [net.Dial](https://pkg.go.dev/net#Dial) for details of the address format.

`address`

* is optional

* cannot be null

### address Type

`string`

## cors

`cors` contains configuration options regarding Cross-Origin-Resource-Sharing.

`cors`

* is optional

* cannot be null

### cors Type

`object` ([cors](config-properties-server-properties-public-properties-cors))
