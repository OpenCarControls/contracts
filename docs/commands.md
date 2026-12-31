# Commands

How a command is delivered, answered and repeated. It matters when the link changes with a command in flight: the phone walks out of Bluetooth range and goes on over the LAN or the MQTT relay, and nobody can tell whether the command, or only its answer, was lost.

## Delivery kinds

Every command has one of three kinds:

| Kind | Means | When the link is lost before the answer |
| --- | --- | --- |
| `send_and_forget` | Losing or repeating it is acceptable (flash the lights). | Not resent. |
| `set_target` | It carries the state to reach (`lock = true`), so sending it again asks for nothing new. | The app may resend it on the new link, with the same `message_id`. |
| `wait_for_ack` | It must run once at most (a toggle). | Never resent. The result is unknown. |

- **Vehicle commands** declare theirs in the vehicle's `meta.toml`, by their field name in the `BasicCommand` and `AdvancedCommand` oneofs (`[command_delivery.basic]`, `[command_delivery.advanced]`). A command that toggles or steps something is never `set_target`.
- **System commands** are all `wait_for_ack`. They need Bluetooth, and the flows that send them (pairing, validation, firmware update) handle a lost link themselves.
- A command the reader doesn't know is `wait_for_ack`.

It is TOML rather than a protobuf option because neither side's protobuf code generator exposes custom options, and both already read `meta.toml`.

## When the link changes

1. The device answers on the link the command came in on. If that link is gone, the answer is dropped.
2. The app resends a `set_target` command, unchanged and with the same `message_id`, if the new link carries it: basic commands go over every link, advanced commands only over Bluetooth. It waits until the device has been heard from on the new link.
3. The app never resends after the response timeout, counted from the first send: a car that acts long after the tap is worse than one that doesn't. It never resends to another vehicle.
4. Otherwise the app reports the result as unknown, not as failed: the command may have run.

The vehicle state is the source of truth: the app shows what the state says, not what the answer said. The device sends its state on every new link, so nothing has to be asked for again.

## Repeated commands

The device ignores a command whose (source, `message_id`) pair it saw recently, on any transport. The source is the one the transport verified, which for a phone is the same over Bluetooth and through the secure channel. This also covers a broker that redelivers a QoS 1 message.

A repeated command is **not answered**. So when the first copy did arrive and only its answer was lost, the resent one gets no answer, and the app reports the result as unknown at the timeout. If the command ran, the state shows it.

## Values

In `[commands]` of `transport.toml`:

- **`response_timeout_ms`**: how long the app waits for the answer, for each transport, once the command is sent. Connecting to the relay or handshaking isn't counted. Firmware updates have their own timeouts (`[firmware_update]`).
- **`dedupe_window_seconds`** and **`dedupe_capacity`**: how long the device remembers a command, and how many. The window is longer than every response timeout, so a resend is always recognised.
