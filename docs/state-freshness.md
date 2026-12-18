# State freshness

A state update says what the car's state is, and three things about how old it is. The app needs them to tell a live state from one the car last sent before it went quiet, and to say since when the car has been in a state.

| Field | Says | Time it gives |
| --- | --- | --- |
| `DeviceToApp.wall_clock_ms` | When the device made the message: it vouches that the car was in this state then. | **Last seen**, for the sealed retained state ([sealed-state.md](sealed-state.md)). |
| `VehicleState.car_data_age_ms` | How long before that the device last received a frame from the car. | **Car last sent data**: the car is asleep, or its bus silent, when this grows. |
| `VehicleState.basic_state_unchanged_ms` | How long before that the basic state last changed. | **Unchanged since** ("Locked since 23:24", "Charging finished at 21:10"). |

## Ages, not times

The two vehicle fields are durations back from the message's own time, not wall-clock times. The device counts them on its uptime, so it has them whether or not it knows the time: over BLE before SNTP, on a device with no network, or for a change it saw before it learned the time. Nothing needs to be backfilled when the clock arrives.

The receiver turns an age into a time with the message's time:

- **Sealed retained state:** `wall_clock_ms` minus the age. The device only publishes it with `wall_clock_ms`.
- **Live state** (BLE, LAN, relay): the time the app received it minus the age, or `wall_clock_ms` minus the age when it is set. The delay of a live link is small next to what these ages are for.

## On the device

- `basic_state_unchanged_ms`: the device remembers its uptime when the encoded basic state last differed from the one before (byte for byte; the first state after boot counts as a change), and sends the time since then. Every field counts: a reading that moves while the car is awake (speed, power, the level while charging) restarts it, so it says the most once the car is parked or asleep.
- `car_data_age_ms`: the vehicle reports when a frame it listens to (one that matches its CAN filters) last arrived, changed or not. A vehicle that doesn't know leaves it unset.
- Both are set on every state update with a basic state: over BLE, through the secure channel (LAN, relay) and in the sealed retained state, counted to that message's `timestamp_ms`.

## In the app

- **Car asleep:** a car awake sends many frames a second, so a `car_data_age_ms` of more than a few seconds (the app uses 15 s) means the car is asleep or its bus silent. The state is then the car's last report: the app says so while connected ("Car asleep"), instead of showing it as live.
- **Last seen and unchanged since:** while offline, the app shows when the device last vouched for the state (`wall_clock_ms` of the sealed state), and since when the state is unchanged, so a refresh of an old state doesn't read as a new report.
- **Notifications** from the sealed state date a change by `basic_state_unchanged_ms` (when charging finished), not by when the background check noticed it.
- A message without these fields (an older device) leaves them unknown: the app shows what it did before.
