`Net` is an important concept in `rabbit-digger`. A `Net` provides `tcp_connect`, `tcp_bind` and `udp_bind` for its users.

A proxy protocol usually implements `tcp_connect` and `udp_bind`, `tcp_bind` is rarely implemented.

`rabbit-digger` provides built-in `Net` that could be used in custom net:

* `noop`
* `local`
* `alias`
* `combine`

### `noop`

This `Net` just return Err(NOT_IMPLEMENTED) for all `Net` methods

### `local`

This `Net` is from your system's net.

### `alias`

This `Net` simply call the `chain` `Net`.

```yaml
net:
  # When other `Net` uses `direct`, it equals to use `local`
  direct:
    type: alias
    chain: local
```

### `combine`

This `Net`'s `tcp_connect`, `tcp_bind` and `udp_bind` is from there different `Net`.

```yaml
net:
  # When other `Net` uses `combined_net`, all TCP connection will pass to `local`, and all UDP packets will pass to `socks5_proxy`.
  # And deny all TCP bind 
  combined_net:
    type: combine
    chain: [local, noop, socks5_proxy]
```
