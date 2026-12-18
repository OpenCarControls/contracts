# Device network

How the device gets onto a network, and how the app sees it. The app sets the device's WiFi network over BLE, usually from the vehicle setup wizard; the LTE uplink, on boards with a modem, is set when the firmware is built. Once the device is on a network, the app reaches it through [LAN direct](lan.md) (WiFi only) and the [MQTT relay](mqtt-relay.md) (WiFi or LTE). The constants below are in [`transport.toml`](../opencar/core/v1/transport.toml), `[wifi]`.

## WiFi network

The device joins one WiFi network, which the app sets over BLE. Nothing about it is compiled into the firmware: until a phone sets one, WiFi is off.

| Command | What it does |
| --- | --- |
| `SetWifiNetworkCommand` | Sets the SSID and the password. Replaces the network set before. |
| `ClearWifiNetworkCommand` | Removes it: the device leaves the network. |
| `ScanWifiNetworksCommand` | Lists the networks the device can see, so the user picks one instead of typing its name. |

- **BLE only, from a validated phone.** These are system commands, so the secure channel drops them (LAN, relay): the password is a secret, and changing the network cuts the LAN connection that would carry the command. A phone that isn't validated for the identified car gets `COMMAND_STATUS_CODE_REJECTED_NOT_VALIDATED`.
- **Checked, then applied at once.** The device checks the sizes (`max_ssid_bytes`, `min_password_bytes` to `max_password_bytes`, or an empty password for an open network) and refuses anything wrong with `COMMAND_STATUS_CODE_FAILED` and a `WifiRefusal`, keeping the old network. Otherwise it stores the network and joins it, without a reboot and without trying it first: the app follows `WifiState.connection` while it is still on Bluetooth, and the user fixes the password there if it is wrong.
- **Write-only password.** The password is never reported back or logged. `SetWifiNetworkCommand` without a `password` keeps the stored one when the SSID is unchanged; for another SSID it is refused (`WIFI_REFUSAL_REASON_INVALID_PASSWORD`).
- **Cleared** by `ClearWifiNetworkCommand`, by the bond reset (power-cycling, see the firmware's `docs/ble.md`) and by erasing the flash.
- **WPA2 and WPA3 personal, or open.** Enterprise networks (a username per user) and WEP aren't supported: a scan marks them `unsupported`.

### Scanning

`ScanWifiNetworksCommand` is answered with `SystemCommandResult.wifi_networks`: at most `max_scan_results` networks, strongest first, one entry per SSID, hidden networks left out. A scan takes a few seconds; the app gives up after `scan_timeout_ms`. A device that is trying to join a network pauses that while it scans, and a device on its network stays on it. 2.4 GHz only on the ESP32 family.

### Reading it back

`SystemState.wifi` (BLE only) carries the SSID, whether a password is set, the connection and, while connected, the signal and the IPv4 address. It is sent when the app subscribes and whenever it changes. `WIFI_CONNECTION_WRONG_PASSWORD` covers the handshake timing out, which is how most access points answer a wrong password; a network out of range shows as `WIFI_CONNECTION_NOT_FOUND`. The device keeps retrying in both cases, so a network that comes back in range is joined without the app.

A device without WiFi (the PC board, which uses its host's network) doesn't send `SystemState.wifi`.

## LTE

The LTE uplink's settings (APN, login, SIM PIN) are compiled into the firmware, so it is online from the first boot. `SystemState.lte` (BLE only) says whether it is, and why not: a SIM problem (`LTE_CONNECTION_SIM_ERROR`, which the device doesn't retry until it restarts, so the SIM doesn't lock), no service, or a modem that doesn't answer. It is sent when the app subscribes and whenever it changes. A device without a modem doesn't send it.

## Which remote access the device can offer

- **On WiFi:** LAN direct runs whenever the device is on WiFi, with nothing to turn on, so the app on the same network reaches it at `SystemState.lan_address`. A broker adds access from anywhere.
- **On LTE only:** a carrier network doesn't let the phone reach the device, so remote access needs a broker (`mqtts://`, see `MqttBrokerState.tls_required`).
- **Neither:** Bluetooth only.

The setup wizard follows this: it offers a broker once the device is on WiFi or LTE, and with WiFi the choice of LAN direct alone.
