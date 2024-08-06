# public Properties

| Property            | Type     | Required | Nullable       | Defined by                                                                                                                                                                                   |
| :------------------ | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [address](#address) | `string` | Optional | cannot be null | [Config](hanko-properties-server-properties-public-properties-address "https://github.com/teamhanko/hanko/backend/config/config#/properties/server/properties/public/properties/address") |
| [cors](#cors)       | `object` | Optional | cannot be null | [Config](hanko-properties-server-properties-public-properties-cors "https://github.com/teamhanko/hanko/backend/config/config#/properties/server/properties/public/properties/cors")       |

## address

`address` is the address of the server to listen on in the form of host:port.

See [net.Dial](https://pkg.go.dev/net#Dial) for details of the address format.

`address`

* is optional

* Type: `string`

* cannot be null

## cors

`cors` contains configuration options regarding Cross-Origin-Resource-Sharing.

`cors`

* is optional

* Type: `object` ([cors](hanko-properties-server-properties-public-properties-cors))

* cannot be null
