# Open Car Contracts 🏎️📡

> [!WARNING]
> **This project is under active construction.** These contracts are pre-1.0 and
> may change. The firmware and app that consume them are experimental and must
> not be used on a real vehicle. There is no warranty (see [LICENSE](LICENSE)).
> This is an independent project, not affiliated with or endorsed by any vehicle
> manufacturer.

This repository is the **Single Source of Truth** for all data communication in the Open Car Controller project. It contains the Protocol Buffer (`.proto`) definitions that dictate exactly how the vehicle hardware and the mobile companion app talk to each other over BLE and MQTT, plus transport-level metadata (for example MQTT topic templates and BLE GATT UUIDs in `opencar/core/v1/transport.toml`).

By separating these contracts into their own repository, we ensure that both the firmware and the mobile app are mathematically guaranteed to stay in sync.

## 🏗️ Architecture: The Envelope Pattern

This project uses an **Envelope Pattern** to route messages.

1. **`opencar/core/v1/` (The Envelope):** `core.proto` and `system.proto` handle routing, timestamps, message IDs, and system health. The envelope carries a `platform_id` (the CRC32 of the vehicle platform name, pre-computed in each platform's `meta.toml`) to identify the vehicle type, but is otherwise agnostic to the specific commands or states within the opaque payload bytes.
2. **`opencar/cars/<platform>/v1/*.proto` (The Payload):** Contains the actual, highly-specific state and commands for a given vehicle. These are compiled into raw bytes and placed inside the core envelope.
3. **`opencar/core/v1/transport.toml` (Transport Bindings):** Defines cross-repo transport details that are not protobuf messages themselves but still must stay in sync, such as MQTT topic templates, BLE GATT service/characteristic UUIDs and the BLE message size limit (`ble.payload`) and chunk framing (`ble.fragmentation`, see [`docs/ble-fragmentation.md`](docs/ble-fragmentation.md)).

4. **[`docs/secure-channel.md`](docs/secure-channel.md) (Secure Channel):** The end-to-end encrypted channel (Noise `IK`) that carries the same messages over the LAN and an MQTT relay, the device identity and client keys it uses (exchanged over BLE with `EnrollClientKeyCommand`), and its [test vectors](docs/secure-channel-vectors.json).

5. **[`docs/lan.md`](docs/lan.md) (LAN Direct):** How the app reaches the device on the local network with no server: the TCP connection that carries the secure channel, and discovery by mDNS and a UDP probe (`[lan]` in `transport.toml`).

6. **[`docs/mqtt-relay.md`](docs/mqtt-relay.md) (MQTT Relay):** How the app reaches the device from anywhere through any MQTT broker, used as an untrusted relay for the secure channel: the per-client topics, client IDs, what the relay carries and how often (`[mqtt]` in `transport.toml`), the broker settings the app sets over BLE and how the device trusts the broker's certificate (`[mqtt.broker_settings]`), and optional broker hardening.

7. **[`docs/sealed-state.md`](docs/sealed-state.md) (Sealed Retained State):** The last-known state the device keeps on the relay's broker, encrypted with a state key only enrolled clients get (`GetStateKeyCommand`), so the app can show it and notify while the car is unreachable; how the key rotates, the frame and its [test vectors](docs/sealed-state-vectors.json), and how the device's wall clock orders states (`[sealed_state]` in `transport.toml`).

8. **[`docs/state-freshness.md`](docs/state-freshness.md) (State Freshness):** How a state update says how old it is: when the device made it, when the car last sent data (a car asleep or a silent bus), and since when the basic state is unchanged.

9. **[`docs/device-network.md`](docs/device-network.md) (Device Network):** How the app sets the device's WiFi network over BLE and scans for networks (`[wifi]` in `transport.toml`), how it reads the WiFi and LTE status back, and which remote access (LAN direct, a broker) each network allows.

10. **[`docs/firmware-update.md`](docs/firmware-update.md) (Firmware Update):** How the app updates the device's firmware over BLE: the signed manifest that says which device an image is for, the transfer and how it resumes (`[firmware_update]` in `transport.toml`), who may update and when, going back to the previous firmware, and moving a device to another car.

11. **[`docs/commands.md`](docs/commands.md) (Commands):** How each command is delivered (send and forget, set a target value, or wait for the answer), declared in each platform's `meta.toml`, what happens when the link changes before the answer, how long the app waits for it and how long the device remembers a command to ignore repeats (`[commands]` in `transport.toml`).

This allows the core firmware to route messages without needing to understand the contents of the payload, keeping the codebase modular. The `platform_id` allows the final destination (like the mobile app) to know which schema to use for decoding.

## 🛠️ How to Use This Repository

Do not copy-paste these files into your project. This repository is designed to be consumed as a **Git Submodule**. Refer to the firmware and mobile app to see how to consume these files.

## 🚨 Contributing Rules (CRITICAL)

Because these contracts dictate communication between physical hardware and remote apps, breaking changes can result in bricked controllers or malfunctioning apps.

If you are submitting a Pull Request to add a new car feature, you **MUST** follow the append-only rule:

1. **NEVER change a field number.** (e.g., `int32 speed = 1;` cannot become `int32 speed = 2;`).

2. **NEVER change a field's data type.**

3. **NEVER delete an existing field.** If a feature is deprecated, leave the field defined and add the `[deprecated = true]` annotation.

4. **ALWAYS append new fields to the bottom of the message.**

5. **USE `optional` for all state fields** to support partial, high-frequency updates without sending unnecessary bytes.

Protobuf is inherently forwards and backwards compatible only if you follow these rules. Older apps will safely ignore new fields, and newer apps will safely handle missing fields from older firmware.

## 🧹 Linting and Formatting

We use [`buf`](https://buf.build/) to manage our Protobuf files. It enforces styling, formatting, and prevents breaking changes.

**Recommended Setup:** This repository includes a Devcontainer configuration. If you open this project in VS Code with the Dev Containers extension (or GitHub Codespaces), the `buf` CLI will be pre-installed and ready to use.

If you prefer to work locally without the devcontainer, you will need to install the `buf` CLI manually.

### Native Windows Setup (Optional)
While the dev container is the primary supported environment, you can set up a local Windows environment by installing the necessary tools directly on your host machine.

1. **Install `buf` CLI:** We recommend using the Windows Package Manager (`winget`):
   ```powershell
   winget install bufbuild.buf
   ```
2. **Install `protoc` (Protocol Buffers Compiler):** 
   ```powershell
   winget install Google.Protobuf
   ```

*(Alternatively, you can download the binaries manually from their respective GitHub release pages and add them to your system `PATH`.)*

Before submitting a PR, ensure your changes pass these checks by running:

*   **Format your files:** `buf format -w`
*   **Lint your files:** `buf lint`
*   **Check for breaking changes:** `buf breaking --against '.git#branch=main'`

## 🏷️ Versioning

This repository uses a **Single Global Version** (e.g., `v1.2.0`).

When a new feature is added to any car, the entire repository's version is bumped.

## Contributing

Contributions are welcome; please read [CONTRIBUTING.md](CONTRIBUTING.md) first and open an issue before starting anything large. Report security problems privately as described in [SECURITY.md](SECURITY.md).
