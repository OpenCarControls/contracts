# LAN direct

LAN direct lets the app talk to the device on the local network (home WiFi) with no server in between. The app connects to the device over TCP and runs the [secure channel](secure-channel.md) on that connection, so the network only sees ciphertext. The constants below are in [`transport.toml`](../opencar/core/v1/transport.toml), `[lan]`.

## Connection

- The device listens on TCP port 4734 (`tcp_port`) while it has an address on the network.
- Every frame on the connection is a secure channel frame prefixed with its length, a 2-byte big-endian integer (`[secure_channel] stream_length_prefix_bytes`). A length of 0 or longer than the largest frame (a transport frame carrying `max_plaintext_bytes`) closes the connection.
- The device accepts up to 2 connections at once (`max_clients`); a device short on RAM may accept fewer (the ESP32-C3 accepts 1). When a new connection arrives and all are taken, it closes a connection that has no session yet if there is one, otherwise it refuses the new connection. It closes a connection that hasn't completed a handshake within `handshake_timeout_ms`, and one whose sessions have all ended (idle, expired or revoked).
- The app gives up on a TCP connection after 3000 ms (`connect_timeout_ms`) and tries the next address.
- A session belongs to the connection it was made on (see "Sessions" in [secure-channel.md](secure-channel.md)): closing the connection ends it.
- The app sends a keepalive (an empty transport frame) when it has sent nothing on its session for 60 s (`keepalive_seconds`), well within the session's idle timeout.
- The device sends each session a system state at least every 5000 ms (`system_state_repeat_ms`), even when nothing changed. The app treats a connection that has received no frame for 15000 ms (`receive_timeout_ms`, three repeats) as dropped: it closes it and looks for the device again. A device that restarted, or left the network, is noticed within that time instead of at the next keepalive.

## What travels over the LAN

The LAN is the **remote tier**, like MQTT and the relay: being on the same network as the car is no proof of being at the car, so only Bluetooth gets the proximity (advanced) tier.

- **State:** the basic state only (no `advanced_state_bytes`), not throttled: when a session starts the device sends the system state and the latest basic state, then each basic state update as it comes.
- **Commands:** a validated phone may send basic vehicle commands, with the same checks as over BLE. Advanced vehicle commands are refused (`COMMAND_STATUS_CODE_REJECTED_UNAVAILABLE`, and reported unavailable in the session's command availability), and system commands stay BLE-only and are dropped (see "Identity and authorization" in [secure-channel.md](secure-channel.md)).
- **`SystemState.lan_address`:** the device's `ip:port`, sent over BLE and through the secure channel (on every transport) when the app subscribes or a session starts, and whenever it changes. The app saves it per vehicle as the last known address.

## Discovery

The app needs the device's address. When the user entered one for the vehicle (for a network where discovery is blocked), the app connects to that address only: no discovery, and no fallback to the others, so a wrong address stays wrong rather than being hidden. Otherwise it tries these in order (`discovery_order`) and stops at the first address where the secure channel handshake with the paired vehicle's pinned device key succeeds:

1. **mDNS** (DNS-SD), for 3000 ms (`[lan.mdns] browse_timeout_ms`).
2. **UDP probe**, for networks that filter multicast.
3. **The last known address** (`SystemState.lan_address` or the last successful discovery).

An address from any of these is only a hint. A wrong host, or someone answering for the device, fails the handshake because the device key is pinned. The app doesn't look for the device while the phone isn't on WiFi.

### mDNS

The device announces the service `_opencar._tcp` on `tcp_port`, with its BLE name as the instance name and two TXT keys:

| Key | Value |
| --- | --- |
| `id` | The device key ID (20 lowercase hex characters) |
| `v` | `protocol_version` in decimal (`1`) |

The app matches on `id`, never on the instance name, and skips a `v` it doesn't know. Nothing else is announced, so the network doesn't learn which car the device is in. The device announces again when its address changes.

### UDP probe

The app broadcasts a probe to UDP port 4735 (`[lan.udp_discovery] port`), to the limited broadcast address (`255.255.255.255`) and to the subnet's broadcast address. A device answers the sender (its source address and port) with a reply. Both are raw bytes, not protobuf, so the device answers without decoding.

**Probe**, 15 bytes (`probe_bytes`):

| Bytes | Field |
| --- | --- |
| 0–3 | `OCDQ` in ASCII (`probe_magic`) |
| 4 | `protocol_version` (`1`) |
| 5–14 | The wanted device key ID as its 10 raw bytes (`[secure_channel] key_id_bytes`), or all zero for any device |

**Reply**, 17 bytes (`reply_bytes`):

| Bytes | Field |
| --- | --- |
| 0–3 | `OCDR` in ASCII (`reply_magic`) |
| 4 | `protocol_version` (`1`) |
| 5–14 | The device's key ID as its 10 raw bytes |
| 15–16 | `tcp_port`, big-endian |

- The device ignores a probe of any other length, magic or version, and one that asks for another device's key ID.
- It sends at most 4 replies per second (`max_replies_per_second`), all senders together, and ignores the probes beyond that. The probe is nearly as long as the reply, so the responder can't amplify traffic.
- The app sends 3 probes 500 ms apart (`probe_count`, `probe_interval_ms`), and waits 1000 ms after the last one (`reply_timeout_ms`). It connects to the address the reply came from, on the reply's port, and ignores replies for other key IDs.

Test vector, for the device key ID `9b4174fd65e9e12b71a9` and `tcp_port` 4734:

```
probe (that device): 4f434451 01 9b4174fd65e9e12b71a9
probe (any device):  4f434451 01 00000000000000000000
reply:               4f434452 01 9b4174fd65e9e12b71a9 127e
```

## Limits

- The LAN needs WiFi. A device with both WiFi and LTE listens on its WiFi network only, while it is joined to it; a device with LTE alone has no LAN.
- Routers with client isolation (common on guest networks) block both discovery and the connection. The app then can't reach the device over the LAN, and falls back to the relay if there is one.
