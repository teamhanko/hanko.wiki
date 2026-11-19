## Version

`v3.2.0`


## extractor Type

`string`

## extractor Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value               | Explanation                                                                                                                                                                                                                                                                             |    |    |
| :------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :- | :- |
| `"direct"`          | Uses the direct network peer address. This is the default and ignores X-Forwarded-For / X-Real-IP.                                                                                                                                                                                      |
| `"x_forwarded_for"` | Uses the X-Forwarded-For header, but only from trusted proxies. Requires trusted_proxies.&#xA;							When using this option ensure the application is not directly reachable from the internet&#xA;							and that your reverse proxy strips or overwrites incoming forwarding headers. |
| `"x_real_ip"`       | Uses the X-Real-IP header, but only from trusted proxies. Requires trusted_proxies.&#xA;							When using this option ensure the application is not directly reachable from the internet&#xA;							and that your reverse proxy strips or overwrites incoming forwarding headers.       |

## extractor Default Value

The default value is:

```json
"direct"
```
