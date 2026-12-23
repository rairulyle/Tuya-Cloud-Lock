# Tuya Cloud Lock

A Home Assistant integration for Wi-Fi Tuya smart locks that only talk to the Tuya cloud.

Battery Wi-Fi locks sleep and connect to the Tuya cloud only when something happens (a key press, the bell key, an unlock). They do not answer on the local network, so LocalTuya cannot reach them, and many have no Bluetooth. This integration listens to the Tuya message service and turns what the lock reports into entities.

It is status only. Nothing can be locked or unlocked from Home Assistant.

## What you get

For each lock:

| Entity | What it is |
|---|---|
| `sensor.<name>` | `locked`, `unlocked`, `open` or `jammed` |
| `sensor.<name>_battery` | Battery level |
| `binary_sensor.<name>_doorbell` | On for a few seconds when the bell key is pressed |
| `event.<name>_unlock` | Fires on every unlock. The event type is the method (`fingerprint`, `password`, `temporary_password`, `card`, `app`, `face`, `key`, `inside`) and `id` is the user or key id on the lock |
| `event.<name>_alarm` | Fires on every alarm the lock raises (wrong fingerprint, wrong password, pry, low battery and so on) |

Most of these locks have no locked/unlocked data point, so the state is derived:

- `unlocked` for the configured number of seconds after any unlock report, then `locked`.
- `open` while the optional open/closed sensor reads `open` (for example a camera state classifier watching a gate).
- `jammed` after a bolt alarm, until the next unlock.

## Requirements

- A cloud project on the [Tuya IoT platform](https://iot.tuya.com) with your Tuya or Smart Life app account linked to it.
- The **Message Service** enabled for that project.
- The project's Access ID and Access Secret.

Tested with Tuya lock categories `jtmspro` and `videolock`.

## Install

With HACS: add this repository as a custom repository of type Integration, install Tuya Cloud Lock, then restart Home Assistant.

By hand: copy `custom_components/tuya_v2` into the `custom_components` folder of your Home Assistant config, then restart Home Assistant.

The integration's domain is `tuya_v2`, a retired Tuya domain. It is used so that Home Assistant shows the Tuya logo for it.

## Set up

1. Go to Settings > Devices & services > Add integration and pick **Tuya Cloud Lock**.
2. Enter the project's Access ID, Access Secret and data center.
3. Pick the lock from the list of your project's devices (or type its device id), and give it a name.

To add another lock or remove one, open the integration and press **Configure**.

## YAML (optional)

A block in `configuration.yaml` still works. It is imported at every start and overwrites what the UI stored, so use one or the other. Keep the credentials and device ids in `secrets.yaml`.

```yaml
tuya_v2:
  client_id: !secret tuya_client_id
  client_secret: !secret tuya_client_secret
  region: us # us, eu, cn or in
  locks:
    - device_id: !secret front_door_lock_device_id
      name: Front Door
      auto_lock_seconds: 5 # optional, default 5
      gate_sensor: sensor.front_gate_state # optional, reads "open" or "closed"
```

To move from YAML to the UI, start Home Assistant once with the block in place, then delete the block. The entry keeps the credentials and locks.

## Privacy

Never commit your Access ID, Access Secret or device ids.
