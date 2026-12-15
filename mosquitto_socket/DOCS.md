# Home Assistant App: Mosquitto broker (unix socket test)

This app is the official Mosquitto broker app with an optional unix socket
listener. All other options work as described in the
[official documentation](https://github.com/home-assistant/app-mosquitto/blob/main/mosquitto/DOCS.md).

Only one Mosquitto app can run at a time: this app uses the same ports and
provides the same `mqtt` service as the official one.

## Option: `unix_socket`

Default value: `false`

If set to `true`, Mosquitto listens on a unix domain socket, in addition to
the network listeners:

```text
/share/core-mosquitto/mosquitto.sock
```

The path is the same as seen from the Home Assistant Core container, because
both containers use the `/share` folder. The app creates the folder.

**Note:** `core-mosquitto` is the hostname of the official app container. This
test app is installed from a custom repository, so its hostname, and with it the
path, starts with the repository identifier. The discovery information
contains the exact path.

Connections over the socket use the same authentication as the network
listeners: a username and password is required, and anonymous connections are
refused.

### Use the socket in Home Assistant

1. Enable `unix_socket` and restart the app.
2. Go to **Settings** > **Devices & services** > **MQTT** and reconfigure the
   broker, or set up a new MQTT entry.
3. Under **Other settings**, set **MQTT transport** to `Unix socket`.
4. Enter the socket path as the broker. The port is ignored.
5. Enter a username and password of a Home Assistant user or of a login
   configured in the app.

TLS and WebSocket settings do not apply to the socket transport.

Automatic discovery advertises the TCP listener on port `1883`. When
`unix_socket` is enabled, the discovery information also contains the socket
path in the `socket` field.
