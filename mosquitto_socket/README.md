# Home Assistant App: Mosquitto broker (unix socket test)

> [!WARNING]
> Test build, not for everyday use. It is built on top of the official
> [Mosquitto broker app](https://github.com/home-assistant/app-mosquitto) and
> uses the same ports and the same `mqtt` service. Do not run both at the same
> time.

MQTT broker for Home Assistant with an optional unix socket listener.

![Supports aarch64 Architecture][aarch64-shield] ![Supports amd64 Architecture][amd64-shield]

## About

This app is the official Mosquitto broker app with one extra option,
`unix_socket`. When enabled, Mosquitto also listens on a unix domain socket in
the shared `/share` folder, so Home Assistant Core can connect without a
network port.

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
