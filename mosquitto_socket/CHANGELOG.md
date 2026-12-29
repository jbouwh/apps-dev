# Changelog

## 0.1.8

- Only add the `unix_socket` option to the configuration when it is set

## 0.1.7

- Make the `unix_socket` option optional

## 0.1.6

- Do not start when something other than a socket exists at the socket path
- Leave the socket folder in place when `unix_socket` is disabled
- Document that apps with write access to `/share` can replace the socket

## 0.1.5

- Wait for the unix socket before advertising it in the discovery information
- Only remove the socket path if it is a socket
- Document the socket permissions and the `share:rw` mapping

## 0.1.4

- Map the `share` folder read-write, so the app can create the socket

## 0.1.3

- Remove a left-over socket when `unix_socket` is disabled

## 0.1.2

- Place the socket in `/share/<app hostname>/mosquitto.sock`
- Advertise the socket path in the discovery information

## 0.1.1

- Fix the init script not being executable, which stopped the app from starting

## 0.1.0

- Initial test build based on the official Mosquitto broker app 7.1.3
- Add the `unix_socket` option
