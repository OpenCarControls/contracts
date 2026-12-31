# Context: Open Car Contracts (Protobuf)

## 📌 Project Role
This repository is the **Single Source of Truth** for all data structures bridging the Rust firmware (ESP32) and the mobile companion app. It is consumed as a Git Submodule by both the firmware and the phone app repositories. 

## 🏗️ Architecture: The Envelope Pattern
We use an opaque payload architecture to keep the core firmware entirely agnostic to vehicle-specific features.
*   **`opencar/core/v1/` (The Envelope):** `core.proto` and `system.proto` handle routing, message IDs, and timestamps. The envelope contains a `platform_id` (CRC32 of the platform name, pre-computed in the platform's `meta.toml`) so the receiver knows how to decode the otherwise opaque payload bytes.
*   **`opencar/cars/<platform>/v1/*.proto` (The Payload):** Vehicle-specific states and commands (e.g., `egmp.proto`, `virtual_car.proto`). These are compiled to bytes and stuffed into the core envelope's payload field.
*   **`opencar/core/v1/transport.toml` (Transport Metadata):** Generic cross-platform transport bindings shared by firmware and the app, such as MQTT topic templates, BLE GATT service/characteristic UUIDs and the BLE message size limit. Treat these values as wire-level contract data just like the `.proto` schemas.
*   **Command delivery:** Every command in a platform's `BasicCommand`/`AdvancedCommand` oneof needs its delivery kind in that platform's `meta.toml` (`[command_delivery]`, see `docs/commands.md`). Add it in the same change as the command; the firmware build fails without it.
*   **BLE message size:** BLE messages are fragmented into chunks (2-byte header and CRC, see `docs/ble-fragmentation.md`), so an encoded `AppToDevice`/`DeviceToApp` must fit in `ble.payload.max_message_bytes` once reassembled. Every field added to a vehicle's state grows its state update; the firmware's vehicle crates test the worst-case size, so a change that no longer fits fails there.

## 📜 Strict Protobuf Rules
*   **Single Global Version:** The entire repository is versioned as one (e.g., `v1.2.0`).
*   **Append-Only:** To maintain forward and backward compatibility, you must follow these rules:
    *   Never change a field number.
    *   Never change a field's data type.
    *   Never delete an existing field. Instead, mark it with `[deprecated = true]`.
    *   Always append new fields to the bottom of a message.
*   **Optional Fields:** Every state field must be marked `optional`. This enables "partial updates" (sending just a 3-byte speed update instead of the full state) which the phone app natively merges into its master state.
*   **Transport Agnostic:** These definitions are identical whether transmitted over BLE (local) or MQTT (remote over LTE).
