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

- `unlocked` for `auto_lock_seconds` after any unlock report, then `locked`.
- `open` while the optional `gate_sensor` entity reads `open` (for example a camera state classifier watching a gate).
- `jammed` after a bolt alarm, until the next unlock.

## Requirements

- A cloud project on the [Tuya IoT platform](https://iot.tuya.com) with your Tuya or Smart Life app account linked to it.
- The **Message Service** enabled for that project.
- The project's Access ID (client id) and Access Secret (client secret).
- The device id of each lock, shown on the project's Devices page.

Tested with Tuya lock categories `jtmspro` and `videolock`.

## Install

With HACS: add this repository as a custom repository of type Integration, install Tuya Cloud Lock, then restart Home Assistant.

By hand: copy `custom_components/tuya_v2` into the `custom_components` folder of your Home Assistant config, then restart Home Assistant.

The integration's domain is `tuya_v2`, a retired Tuya domain. It is used so that Home Assistant shows the Tuya logo for it.

## Configure

Add this to `configuration.yaml` and restart. Keep the credentials in `secrets.yaml`.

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

The YAML is imported into a config entry at startup and imported again whenever it changes.

## Privacy

Never commit your Access ID, Access Secret or device ids. Use `!secret` for all of them.
