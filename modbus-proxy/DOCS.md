# modbus-proxy

Most modbus devices accept one connection only. This app connects to the
device and lets several clients use it at the same time.

## Setup

1. Stop every client which is connected to the modbus device. The device may
   need a moment before it accepts the connection of the proxy.
2. Open the **Configuration** tab and set the address of your device.
3. Start the app. The first start takes a while: the app is built on your
   system.
4. Point your clients to the address of Home Assistant and the listen port
   (502) instead of the device.

Leave the listen port at 502, in the options and in the network section.

## Options

### One device

```yaml
upstreamhost: 192.168.1.212   # address of the modbus device
upstreamport: 502             # its modbus port
listenport: 502               # port for the clients
connection_time: 0.1          # seconds to wait after connecting
timeout: 10                   # seconds to wait for a reply
loglevel: INFO                # INFO, DEBUG or ERROR
```

### Several devices

Each device gets its own listen port. Add a `devices` list (YAML mode):

```yaml
devices:
  - upstreamhost: 192.168.1.212
    upstreamport: 502
    listenport: 502
  - upstreamhost: 192.168.1.213
    upstreamport: 502
    listenport: 503
    timeout: 5            # optional, for this device
    connection_time: 0.5  # optional, for this device
    attempts: 2           # optional, for this device
    cache_ttl: 10         # optional, for this device
```

- With a `devices` list the single device options (`upstreamhost`,
  `upstreamport`, `listenport`) are not used.
- Each `listenport` must be unique and must be enabled in the network
  section. Ports 502 to 510 are there; map each one you use to the same
  number.

### Slow device, several clients

A modbus device answers one request at a time. If several clients ask a slow
device the same things, they wait for each other. These options help. Without
them the app works as before.

```yaml
cache_ttl: 30                  # seconds; repeated reads come from memory
attempts: 2                    # how often a request is tried
timeouts_before_reconnect: 3   # keep the connection after a missed reply
reconnect_delay: 0             # seconds to wait before connecting again
request_delay: 0               # seconds between two requests
rewrite_transaction_id: true   # the proxy numbers the requests itself
error_reply: false             # tell clients when the device did not answer
stats_interval: 300            # seconds; log a summary
clients:                       # exceptions, by client address
  - host: 192.168.1.10
    cache_ttl: 0               # always asks the device
    priority: high             # is served before the others
```

| Option | Default | Meaning |
|---|---|---|
| `cache_ttl` | `0` | A read answered less than this many seconds ago is answered from memory. A write empties the cache. `0` is off. |
| `clients` | none | `cache_ttl` and `priority` (`high`, `normal`, `low`) for one client address. |
| `attempts` | `2` | How often a request is tried. The device is blocked for `timeout` × `attempts` at most. |
| `timeouts_before_reconnect` | `1` | Missed replies in a row before the proxy connects again. `1` reconnects after every missed reply. |
| `reconnect_delay` | `0` | Seconds to wait before connecting again after a failure. |
| `request_delay` | `0` | Seconds between two requests to the device. |
| `rewrite_transaction_id` | `true` | The proxy numbers the requests itself, so a late reply is never taken for the reply to a later request. |
| `error_reply` | `false` | If the device does not answer, the client gets a modbus error (0x0B) and stays connected. If off, its connection is closed. |
| `stats_interval` | `0` | Seconds between two summaries in the log. `0` is off. |

Good to know:

- **Client addresses.** Home Assistant on the same machine has the address
  of that machine. The log shows the address of every client which connects.
  Right after a restart of the app, a client from another machine can show
  up with an address of the internal network (172.30.32.1) until it connects
  again. It then gets the general settings, not its own.
- **Safe choice.** Leave the general `cache_ttl` at `0` and give a cache only
  to the clients you list. A client the app does not know then always gets
  fresh values.
- **Fresh values.** Give a client which needs exact, current values
  `cache_ttl: 0`. Its reads also refresh the cache for the others.
- **Priority.** A request which is on its way is never interrupted. A busy
  `high` client can keep `low` clients waiting.
- **Huawei dongles** often ignore the first request on a new connection and
  need more than a minute after several new connections. Use
  `timeouts_before_reconnect: 3` and keep `attempts: 2`.
- **Summary.** With `stats_interval` the log shows how many requests came in,
  how many were answered from the cache and how busy the device was.

## Known limits

- Modbus TCP only. Modbus RTU needs an adapter which speaks Modbus TCP.
- The cache covers reads (function codes 1 to 4). Everything else always
  goes to the device.
- Options for a single client apply to all devices.

## Help

Questions and bugs: <https://github.com/Akulatraxas/ha-modbusproxy/issues>.
Add your options and the log of the app.

## Credits and license

The app is licensed under Apache 2.0. It runs
[modbus-proxy](https://github.com/tiagocoutinho/modbus-proxy) by Tiago
Coutinho (GPLv3), with changes from
<https://github.com/traktore-org/modbus-proxy>.
