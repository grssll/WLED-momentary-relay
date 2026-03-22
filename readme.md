# Momentary Relay Usermod

Standalone WLED usermod that pulses a relay ON for a fixed duration, then turns it off automatically. No Home Assistant or external logic needed.

## Features
- Up to 4 relays (configurable at compile time)
- Fixed pulse duration set at compile time (default 1000ms)
- Trigger via MQTT message or WLED button press
- HTTP API for manual testing
- Inline trigger buttons in WLED Info panel
- Active-high or active-low relay support

## Compile-time defines (platformio.ini `build_flags`)

| Define | Default | Description |
|---|---|---|
| `MOMENTARY_RELAY_MAX_RELAYS` | `4` | Number of relays |
| `MOMENTARY_RELAY_PINS` | `-1` | GPIO pins, comma-separated e.g. `5,4,14,12` |
| `MOMENTARY_RELAY_PULSE_MS` | `1000` | Pulse duration in milliseconds |
| `MOMENTARY_RELAY_INVERTS` | `false` | Active-low per relay e.g. `false,false,false,false` |
| `MOMENTARY_RELAY_BUTTONS` | `-1` | WLED button index per relay e.g. `0,1,-1,-1` |

## platformio.ini example (Wemos D1 Mini, relay on D1/GPIO5, 1s pulse, button 0)

```ini
[env:d1_mini_momentary_relay]
board = d1_mini
platform = ${common.platform_wled_default}
platform_packages = ${common.platform_packages}
board_build.ldscript = ${common.ldscript_4m1m}
build_unflags = ${common.build_unflags}
build_flags = ${common.build_flags} ${esp8266.build_flags}
  -D WLED_RELEASE_NAME=\"D1Mini_MomRelay\"
  -D WLED_DISABLE_PARTICLESYSTEM2D
  -D MOMENTARY_RELAY_MAX_RELAYS=4
  -D MOMENTARY_RELAY_PINS=5,4,14,12
  -D MOMENTARY_RELAY_PULSE_MS=1000
  -D MOMENTARY_RELAY_INVERTS=false,false,false,false
  -D MOMENTARY_RELAY_BUTTONS=0,-1,-1,-1
lib_deps = ${esp8266.lib_deps}
monitor_filters = esp8266_exception_decoder
custom_usermods = momentary_relay
```

## MQTT API

Subscribe topic (auto-subscribed on connect):
```
<deviceTopic>/mrelay/#
```

Trigger relay N:
```
Topic:   wled/<mac>/mrelay/<N>/command
Payload: trigger   (or "on")
```

Status published on each pulse start/end:
```
Topic:   wled/<mac>/mrelay/<N>
Payload: on | off
```

## HTTP API

Trigger relay 0:
```
GET http://[device-ip]/mrelay?trigger=0
```

Get status of all relays:
```
GET http://[device-ip]/mrelay
```

## Home Assistant example (1-line trigger)

```yaml
- service: mqtt.publish
  data:
    topic: wled/3afc42/mrelay/1/command
    payload: "trigger"
```

No delay or second publish needed — the ESP handles the off automatically.

## Wemos D1 Mini suggested GPIO wiring

| Relay | GPIO | D1 Mini pin |
|---|---|---|
| 0 | 5 | D1 |
| 1 | 4 | D2 |
| 2 | 14 | D5 |
| 3 | 12 | D6 |
