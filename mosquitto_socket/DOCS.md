# Home Assistant App: Mosquitto broker (unix socket test)

This app is the official Mosquitto broker app with an optional unix socket
listener. All other options work as described in the
[official documentation](https://github.com/home-assistant/app-mosquitto/blob/main/mosquitto/DOCS.md).

Only one Mosquitto app can run at a time: this app uses the same ports and
provides the same `mqtt` service as the official one.

## Option: `unix_socket` (optional)

This option is not part of the default configuration. To see it on the
**Configuration** tab, turn on **Show unused optional configuration options**.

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

The socket is owned by `root` and only accessible to `root`, so the client must
run as `root` to connect. The app needs write access to the shared folder
(`share:rw`) to create the socket, also when the option is disabled.

When the option is disabled, the socket is removed again. The folder is left in
place.

If something other than a socket already exists at the socket path, the app does
not start and logs an error. Remove it or disable the option.

A unix socket has no server authentication, so every app with write access to
`/share` can replace the socket and capture the credentials of a client that
connects through it. Only enable `unix_socket` if all apps with write access to
the shared folder are trusted.

### Use the socket in Home Assistant

1. On the **Configuration** tab, turn on **Show unused optional configuration
   options**, enable `unix_socket`, save and restart the app.
2. When the MQTT integration is set up through the discovery or the app, Home
   Assistant asks whether to connect through the unix socket (recommended) or
   over the network.
3. To change an existing entry, go to **Settings** > **Devices & services** >
   **MQTT**, choose **Reconfigure** and select **Through a unix socket**. The
   socket path is suggested when it is known.
4. Enter a username and password of a Home Assistant user or of a login
   configured in the app.

The host, port, TLS and WebSocket settings of the entry are kept, but not used
while the unix socket is used.

Automatic discovery advertises the TCP listener on port `1883`. When
`unix_socket` is enabled and the socket exists, the discovery information also
contains the socket path in the `socket` field.
