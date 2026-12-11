## Version

`v3.2.2`


## ip Type

`object` ([Details](config-properties-server-properties-ip))

conditional

* if: [Untitled undefined type in Config](config-properties-server-properties-ip-if "check type definition")

* then: [Untitled undefined type in Config](config-properties-server-properties-ip-then "check type definition")

# ip Properties

| Property                            | Type     | Required | Nullable       | Defined by                                                                                                                                                                                               |
| :---------------------------------- | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [extractor](#extractor)             | `string` | Optional | cannot be null | [Config](config-properties-server-properties-ip-properties-extractor "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/server/properties/ip/properties/extractor")             |
| [trusted_proxies](#trusted_proxies) | `array`  | Optional | cannot be null | [Config](config-properties-server-properties-ip-properties-trusted_proxies "https://github.com/teamhanko/hanko/backend/v3/config/config#/properties/server/properties/ip/properties/trusted_proxies") |

## extractor

`extractor` determines how the client IP address is resolved.

The default `direct` uses the direct network peer address and ignores forwarding headers.
Use `x_forwarded_for` or `x_real_ip` only when Hanko is deployed behind trusted reverse proxies.

When using x_forwarded_for or x_real_ip, ensure the application is not directly reachable from the internet and
that your reverse proxy strips or overwrites incoming forwarding headers.

`extractor`

* is optional

* cannot be null

### extractor Type

`string`

### extractor Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value               | Explanation                                                                                                                                                                                                                                                                             |    |    |
| :------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :- | :- |
| `"direct"`          | Uses the direct network peer address. This is the default and ignores X-Forwarded-For / X-Real-IP.                                                                                                                                                                                      |
| `"x_forwarded_for"` | Uses the X-Forwarded-For header, but only from trusted proxies. Requires trusted_proxies.&#xA;							When using this option ensure the application is not directly reachable from the internet&#xA;							and that your reverse proxy strips or overwrites incoming forwarding headers. |
| `"x_real_ip"`       | Uses the X-Real-IP header, but only from trusted proxies. Requires trusted_proxies.&#xA;							When using this option ensure the application is not directly reachable from the internet&#xA;							and that your reverse proxy strips or overwrites incoming forwarding headers.       |

### extractor Default Value

The default value is:

```yaml
direct
```

## trusted_proxies

`trusted_proxies` contains CIDR ranges of reverse proxies that are trusted to provide client IP headers.

Required when `extractor` is `x_forwarded_for` or `x_real_ip`.
Do not configure public client IP ranges here. Only configure your own reverse proxies,
load balancers, or ingress controllers.

`trusted_proxies`

* is optional

* cannot be null

### trusted_proxies Type

`string[]`
