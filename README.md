# Home Assistant AddOn Modbus Proxy

Allows you to connect multiple clients to one single modbus server. Usally one modbus server only allows a single connection and denies any more clients. 

The addon is only tested and compatible with hassio supervisor. 

## Installation
[![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FAkulatraxas%2Fha-modbusproxy)
- Add This [Repository](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FAkulatraxas%2Fha-modbusproxy) (Or click Button above)
- Install ModBusProxy from the Add-On Store

## Configuration
- Stop all Clients that currently connect to the modbus server. The Server might need some time before another client (our proxy) can connect.
  - In case you are using solaredge-modbus in homeassistant you can change the server address here: /config/.storage/core.config_entries. 
- Before starting go to the configuration page and set the ip of your modbus server. 
- Start The Add-On
  - This may take a while on the first start as it builds the cointainer locally. If there is more interest ill switch to prebuild containters.
- Configure Your Clients to connect to your HA IP and choosen port.
- I recommend not to change the listenport in neither the network section nor the listenport. 

### Multiple upstream devices
You can proxy several modbus servers at once. Each device gets its own listen port. Add a `devices` list in the add-on configuration (YAML mode):

```yaml
devices:
  - upstreamhost: 192.168.1.212
    upstreamport: 502
    listenport: 502
  - upstreamhost: 192.168.1.213
    upstreamport: 502
    listenport: 503
    timeout: 5            # optional, overrides the global timeout
    connection_time: 0.5  # optional, overrides the global connection_time
loglevel: INFO
```

Notes:
- When the `devices` list is set, the single device options (`upstreamhost`, `upstreamport`, `listenport`) are ignored. Without a `devices` list the add-on behaves exactly as before.
- Each `listenport` must be unique and must also be enabled in the Network section of the add-on. Ports 502 to 510 are available there; map each one you use to the same number as the `listenport` of the device.

### Slow device, several clients
A modbus device answers one request at a time. If several clients ask a slow device the same things, they wait for each other. These options help. All are off by default.

```yaml
cache_ttl: 30                  # seconds; repeated reads are answered from memory
attempts: 2                    # how often a request is tried
timeouts_before_reconnect: 3   # keep the connection after a missed reply
reconnect_delay: 0             # seconds to wait before connecting again
request_delay: 0               # seconds between two requests
rewrite_transaction_id: true   # the proxy numbers the requests itself
error_reply: false             # tell clients when the device did not answer
stats_interval: 300            # seconds; log a summary
clients:                       # exceptions, by client address
  - host: 192.168.1.10
    cache_ttl: 0       # always asks the device
    priority: high     # is served before the others
```

- **cache_ttl**: a read answered less than this many seconds ago is not sent to the device again. A write empties the cache. `0` means off.
- **clients**: settings for one client address. A client with `cache_ttl: 0` always gets a fresh value. `priority` is `high`, `normal` or `low` and decides who is served first when several clients wait. Home Assistant on the same machine has the address of that machine.
- **attempts**: how often a request is tried before the client gets no answer. The device is blocked for `timeout` × `attempts` at most. Keep `2` for Huawei dongles: they often ignore the first request on a new connection.
- **timeouts_before_reconnect**: missed replies in a row before the proxy connects again. `1` closes the connection after every missed reply, as before. A Huawei dongle needs more than a minute before it answers on a new connection: use `3` there.
- **reconnect_delay**, **request_delay**: pauses for devices which need a moment before the next connection or request.
- **rewrite_transaction_id**: the proxy numbers the requests to the device itself, so a late reply can never be taken for the reply to a later request. Clients get their own number back. Leave it on.
- **error_reply**: if the device did not answer, the client gets a modbus error (0x0B) and stays connected. Without it the client's connection is closed, as before.
- **stats_interval**: logs how many requests came in, how many were answered from the cache and how busy the device was.
- Give a client which needs exact, current values (for example one that compares a clock) `cache_ttl: 0`.
- A late reply from the device is dropped and no longer handed to the next client.
- An error reply with a wrong length (seen on Marstek batteries) no longer blocks all clients until the timeout.

`cache_ttl` and `attempts` can also be set per device in the `devices` list.

All options are described in the **Documentation** tab of the app and in [DOCS.md](modbus-proxy/DOCS.md).

### Configuration Tab
<img width="382" alt="image" src="https://user-images.githubusercontent.com/103323/163730831-3b757097-c47f-4420-aebe-9fd357b12db4.png">

### Output after Start
<img width="935" alt="image" src="https://user-images.githubusercontent.com/103323/163732834-0ccc2bcd-94eb-4506-bdd1-5466fb82e76a.png">



## Mentions
This addon uses the modbus-proxy of tiagocoutinho:
- https://github.com/tiagocoutinho/modbus-proxy

## Contribution
- Multi-Device Support by @jomach
