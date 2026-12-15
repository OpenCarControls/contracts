# MQTT relay

The MQTT relay lets the app reach the device from anywhere (LTE, another network) through any MQTT broker the user runs: a Mosquitto container, Home Assistant's Mosquitto add-on, a hosted broker. The broker only moves [secure channel](secure-channel.md) frames between the app and the device. It is **not trusted**: it sees ciphertext, and can't read the state or forge a command. The constants below are in [`transport.toml`](../opencar/core/v1/transport.toml), `[mqtt]`.

There is no plaintext path: the device accepts nothing from MQTT but secure channel frames, and sends nothing else there. The plaintext topics (`command_topic_template`, `data_topic_template`) and `SystemState.mqtt_client_id` are deprecated. An older app build loses remote access (Bluetooth still works).

## Topics

Each MQTT message carries exactly one frame, with no length prefix. Frames are published with QoS 1 (`qos`) and never retained (`retain`), except the sealed retained state on its own topic. QoS 1 can deliver a frame twice; the channel's replay window drops the copy.

| Topic | Template | Publisher | Subscriber |
| --- | --- | --- | --- |
| Client → device | `opencar/{device_key_id}/d/{client_key_id}` | the client | the device, with `opencar/{device_key_id}/d/+` |
| Device → client | `opencar/{device_key_id}/c/{client_key_id}` | the device | that client |
| Retained state | `opencar/{device_key_id}/state` | the device: the sealed retained state ([sealed-state.md](sealed-state.md)), retained | any enrolled client |

- `{device_key_id}` is the device key ID ([secure-channel.md](secure-channel.md), "Keys and enrollment"). `{client_key_id}` is the client's key ID, derived from the client's static public key the same way: the lowercase hex of the first 10 bytes (`[secure_channel] key_id_bytes`) of its BLAKE2s-256 hash.
- **One topic per client, in both directions.** The device answers on the client topic with the `{client_key_id}` the frame arrived on: the handshake response, transport frames, and the unknown session frame (which it could not route otherwise, since it doesn't know that session's client). Other clients' traffic stays off a phone's mobile data, and a broker ACL can keep each client to its own two topics.
- **Handshake check:** the device drops a handshake init whose client static key doesn't have the key ID of the topic it arrived on, as it drops one for an unknown key. The topic is only routing: the handshake authenticates the client.
- **Sessions** belong to the device's connection to the broker (the transport connection in "Sessions" of [secure-channel.md](secure-channel.md)): when the device reconnects to the broker, its relay sessions end, and the next transport frame from each client gets an unknown session frame, after which the client handshakes again. The app keeps its session across its own broker reconnects: the device still has it.
- **A device with WiFi and LTE** connects to the broker over WiFi while it is joined to its network, and over LTE otherwise. Moving between them is a broker reconnect: the relay sessions end and the clients handshake again.

## Client IDs

- The device connects with its device key ID as the MQTT client ID (`device_client_id_template`).
- The app connects with its client key ID, a dash and 4 random bytes in lowercase hex (`app_client_id_template`, `app_client_id_random_bytes`), new for each connection, so two instances of the app (or a reconnect racing the old connection) don't take over each other's broker session. That is 29 characters: MQTT 5 brokers only have to accept 23, but Mosquitto, EMQX, HiveMQ and the Home Assistant add-on accept longer ones.

## What travels over the relay

The relay is the **remote tier**, like the LAN ([lan.md](lan.md), "What travels over the LAN"):

- **Commands:** a validated phone may send basic vehicle commands, with the same checks as over BLE. Advanced vehicle commands are refused (`COMMAND_STATUS_CODE_REJECTED_UNAVAILABLE`, and reported unavailable in the session's command availability). System commands stay BLE-only and are dropped.
- **State:** the basic state only, throttled for mobile data. While the app is in the foreground it sends a heartbeat (`AppToDevice.heartbeat`) through its session every 15 s (`heartbeat_seconds`). A session that had an inbound frame within 35 s (`activity_window_seconds`) is **active**: it gets each basic state update, at most one per 1000 ms (`min_state_interval_ms`, the newest one wins). Otherwise it is **idle** and gets the newest basic state every 30 s (`idle_state_interval_seconds`). When a session starts it gets the system state and the latest basic state at once.
- **System state:** the session's command availability, the device's LAN address and the state key epoch ([sealed-state.md](sealed-state.md)), when the session starts, whenever one changes, and at least every 30000 ms (`system_state_repeat_ms`) while unchanged. The app treats its session as lost when nothing arrived for 90000 ms (`receive_timeout_ms`, three repeats) and handshakes again.
- Nothing is sent to a client without a session: with no session open, the device publishes nothing on the relay.

## The broker

The broker is a relay, not the security model: the secure channel authenticates both ends and encrypts everything. Broker authentication and TLS are **optional hardening**, against people using your broker for their own traffic and against metadata leaks. Any of these works:

| Connection | Authentication |
| --- | --- |
| `mqtt://` (TCP, port 1883) | none, or username and password |
| `mqtts://` (TLS, port 8883) | none, or username and password |

`mqtts://` works like HTTPS: only the broker needs a certificate, and nobody has to make one for the device or the phones (see "Broker settings" below). Client certificates (mTLS) are not supported: the device and the app don't present one, so a broker that requires them refuses both. The secure channel already authenticates the phone and the device to each other, and a login keeps strangers off the broker.

A device with LTE only accepts a `mqtts://` broker: over the internet, plain MQTT shows the broker's password and who talks to the device. A device with WiFi and LTE uses one broker address for both, so the rule applies to it too.

With `mqtt://` a username and password travel in clear text: whoever can see the traffic can use the broker with them, but still can't read or send anything to the car.

**What the broker (and anyone who can watch plain `mqtt://` traffic) can still see:** which device key IDs and client key IDs talk to each other, when, how often and how much (frame sizes). Not what the frames say. TLS hides this from the network, not from the broker.

### Mosquitto ACL

A broker shared with others should keep each client to its own topics. A suggested Mosquitto `acl_file`, with one broker user per device and per phone (the app shows its client key ID and the device key ID in its relay settings; the IDs below are those of the test vectors):

```
# The device: username = its device key ID
user 1e1c177be4a37ca2c0ea
topic read opencar/1e1c177be4a37ca2c0ea/d/+
topic write opencar/1e1c177be4a37ca2c0ea/c/+
topic write opencar/1e1c177be4a37ca2c0ea/state

# A phone, with client key ID 6c9a288323521dc27247
user alice-phone
topic write opencar/1e1c177be4a37ca2c0ea/d/6c9a288323521dc27247
topic read opencar/1e1c177be4a37ca2c0ea/c/6c9a288323521dc27247
topic read opencar/1e1c177be4a37ca2c0ea/state
```

Without an ACL, another user of the broker can't read or forge anything either, but can flood the device's topics. The device bounds the work that costs it ([secure-channel.md](secure-channel.md), "Handshake rate").

## Broker settings

The app sets the device's broker over BLE: it is the only way to give the device one, since nothing about the broker is compiled into the firmware. Until a phone sets one, the relay is off.

| Command | What it does |
| --- | --- |
| `SetMqttBrokerCommand` | Sets the URL, the username, the password and how to trust the broker's certificate. Replaces what was set before. |
| `ClearMqttBrokerCommand` | Removes them: the device turns the relay off. |

`SetMqttClientCertificateCommand` (mTLS) and `MQTT_BROKER_SOURCE_BUILT_IN` (a broker compiled into the firmware) are deprecated. Devices ignore an empty `SetMqttClientCertificateCommand` (what older apps sent when there was no certificate), refuse one with a certificate, and forget any client certificate they stored before. New apps don't send it.

- **BLE only, from a validated phone.** These are system commands, so the secure channel drops them (LAN, relay): they carry the broker's password and decide whom the device trusts. A phone that isn't validated for the identified car gets `COMMAND_STATUS_CODE_REJECTED_NOT_VALIDATED`.
- **Checked, then applied at once.** The device checks what it can without the network (the URL, the sizes in `[mqtt.broker_settings]`, that the CA certificate parses, the LTE rule) and refuses anything wrong with `COMMAND_STATUS_CODE_FAILED` and a `MqttBrokerRefusal`, keeping the old settings. Otherwise it stores them and reconnects to the broker with them, without a reboot. It doesn't try them before replacing the old ones: the app follows `MqttBrokerState.connection` while it is still on Bluetooth, and the user fixes them there if they don't work.
- **Write-only secrets.** The password is never reported back or logged. `SetMqttBrokerCommand` without a `password` keeps the stored one, so the app can change the rest without asking for it again.
- **Cleared** by `ClearMqttBrokerCommand`, by the bond reset (power-cycling, see the firmware's `docs/ble.md`) and by erasing the flash.

### Trusting the broker

Every `mqtts://` broker is checked. There is no mode without verification.

| Trust mode | The broker's certificate must | For |
| --- | --- | --- |
| `public_roots` | chain to one of the public roots below, and name the URL's host | a broker with a certificate from a public authority (Let's Encrypt, ...) |
| `ca_certificate_der` | chain to this CA certificate, and name the URL's host | a private CA, or a public root the firmware lacks |
| `pinned_public_key_sha256` | have this public key: the SHA-256 of its DER SubjectPublicKeyInfo. The chain and the name aren't checked | a self-signed certificate, accepted once in the app |

The key is pinned rather than the certificate, so a renewed certificate that keeps its key still works. The device has no clock it can trust, so it doesn't check the certificates' dates.

The app follows the same rules for its own connection: it trusts the phone's authorities with no CA, and asks the user once before trusting a certificate they don't vouch for. It sends the same trust to the device, so the device trusts what the phone does (`MqttBrokerState.trust_fingerprint`).

### Public roots

Every firmware with TLS ships with at least the roots in `[mqtt.broker_settings] public_roots`: Let's Encrypt (ISRG Root X1 and X2), Google Trust Services (GTS Root R1 and R4), Amazon, DigiCert Global Root G2 and USERTrust RSA (ZeroSSL, Sectigo). They change with firmware releases. For a broker whose root isn't there, the app sends that root as `ca_certificate_der`.

### Reading the settings back

`SystemState.mqtt_broker` (`MqttBrokerState`, BLE only) carries where the settings come from, the URL, the username, whether a password is set, the trust mode and its fingerprint, whether the firmware supports TLS and requires it (LTE), and whether the device reaches the broker:

| `MqttBrokerConnection` | Meaning |
| --- | --- |
| `NOT_CONFIGURED` | no broker: the relay is off |
| `NO_NETWORK` | no WiFi or LTE to reach it |
| `CONNECTING` | connecting, before the first result |
| `CONNECTED` | connected and subscribed |
| `UNREACHABLE` | the host doesn't resolve, doesn't accept the connection, or stopped answering |
| `CERTIFICATE_NOT_TRUSTED` | the certificate doesn't chain to the trust, doesn't name the host, or has another key than the pinned one |
| `TLS_FAILED` | the TLS handshake failed for another reason (no common cipher, a client certificate wanted, which the device doesn't have; with TLS 1.3 a missing client certificate is rejected after the client's side of the handshake, so it shows as `UNREACHABLE`) |
| `LOGIN_REFUSED` | the broker refused the username and password, or wants them |
| `REFUSED` | the broker refused the connection for another reason, or the subscription (its ACL) |
| `OUT_OF_MEMORY` | the device didn't have the memory for the TLS handshake; it retries, and restarts when that keeps failing |

While the device retries after a failure it keeps reporting that failure, until a connection works. The device sends it when the app subscribes and whenever it changes.

## Limits

- The device must be online to answer. A device that is off, asleep or out of coverage looks the same to the app: its handshake times out (`[secure_channel] handshake_timeout_ms`). For that case the app shows the last-known state, which the device keeps on the broker ([sealed-state.md](sealed-state.md)).
- Frames on the relay are at most a transport frame carrying `max_plaintext_bytes`, about 4 KB: within every broker's default message size limit.
