# Firmware update

How the app updates the device's firmware over BLE. The phone downloads a release and sends it to the device, which checks that it is genuine and meant for it, writes it next to the running firmware, and restarts into it. If the new firmware doesn't work, the device goes back to the old one by itself.

The messages are in [`firmware.proto`](../opencar/core/v1/firmware.proto) and the constants below in [`transport.toml`](../opencar/core/v1/transport.toml), `[firmware_update]`.

## The package

A release has one `FirmwarePackage` file per vehicle platform and hardware profile, with the extension `package_extension`. It holds the image and a signed `FirmwareManifest`: the platform, the hardware profile, the version, and the image's size and SHA-256.

The signature is Ed25519, over `signature_label`, a `0x00` byte and the encoded manifest. It covers the manifest's bytes as they are in `SignedFirmwareManifest.manifest`, so nobody has to encode the manifest the same way twice. The device decodes the manifest only after the signature checks out.

**The device decides.** It trusts neither the app nor the phone for the image: the public keys it accepts are compiled into its firmware. Release firmware accepts only the release key. A development build also accepts its developer's own key.

## Who and when

- **BLE only.** The secure channel (LAN, relay) drops these commands like other system commands.
- **Who:** the same phones as `RestartCommand`. Any bonded phone while no phone is validated for the car, a validated phone after that (`COMMAND_STATUS_CODE_REJECTED_NOT_VALIDATED` otherwise).
- **When:** the car is in park, or the device hears no car (a sleeping car, or a device on a desk). It is checked when the update starts and again when it finishes, since that is when the device restarts. Sending the image in between does nothing to the running firmware.
- **The user decides.** The app offers an update; neither side installs one alone.

## The transfer

| Step | Command | Answer |
| --- | --- | --- |
| 1 | `StartFirmwareUpdateCommand` with the signed manifest | `FirmwareUpdateProgress`, with where to start |
| 2 | `FirmwareDataCommand`, repeated | `FirmwareUpdateProgress`, once the piece is in flash |
| 3 | `FinishFirmwareUpdateCommand` | `FirmwareUpdateProgress`, then the device restarts |

- **Pieces** are `max_data_bytes` long, except the last one, and are sent in order. The app may have `max_data_in_flight` of them without an answer, so the link stays busy while the device writes.
- **A lost piece** (a BLE message is dropped when a chunk goes missing) shows as `FIRMWARE_REFUSAL_REASON_WRONG_OFFSET` on the next one, with the offset to go on from, or as no answer within `answer_timeout_ms`. The app then sends `StartFirmwareUpdateCommand` again.
- **Resuming.** Starting again with the same manifest goes on after the last piece the device accepted (it may still be writing it), also after a disconnect, and also from another phone that may update. The phone that started last is the one sending. Another manifest starts over, except while the device checks an image (`FIRMWARE_REFUSAL_REASON_BUSY`). The device forgets the update when it restarts, or after `idle_timeout_seconds` with nothing received.
- **Finishing.** The device reads the image back from flash and compares its SHA-256 with the manifest's, then selects it for the next boot. `FIRMWARE_REFUSAL_REASON_CAR_NOT_PARKED` here keeps the image: the app asks the user to park and finishes again.
- **Cancelling** (`CancelFirmwareUpdateCommand`, from any phone that may update) or stopping halfway leaves the running firmware as it was.

## Trial and going back

The new firmware starts on trial (`FirmwareState.on_trial`). It confirms itself once it runs properly. If the device restarts before that, for any reason, it goes back to the previous firmware and reports `FirmwareState.rolled_back`. The app compares `SystemState.firmware_version` with the version it sent, waits for `on_trial` to end, and only then tells the user that the update worked.

No update can start during the trial: the other slot holds the firmware to go back to.

Installing an older version is an ordinary update: the device doesn't compare versions.

## Another car

An image for another vehicle platform moves the device to another car. It is refused (`FIRMWARE_REFUSAL_REASON_OTHER_PLATFORM`) unless `StartFirmwareUpdateCommand.allow_platform_change` is set, which the app does only after the user picked the new car.

Once the new firmware is confirmed, the device forgets what belongs to the old car and keeps the rest:

| Forgotten | Kept |
| --- | --- |
| The CAN read-write approval | The bonded phones |
| The phone validations | The device's identity and the phones' remote keys |
| | The WiFi network and the broker settings |

The phones validate again in the new car. Until the new firmware is confirmed nothing is erased, so a device that goes back still works with the old car.

The device's `platform_id` changes with it, and the app must use the new one from the first message after the restart: the device drops messages for another platform.
