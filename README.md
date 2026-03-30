# HA Media Controller

Home Assistant automations to control a home cinema and hi-fi system using a Philips Hue Dimmer Switch — replacing the [hue-media-controller](https://github.com/DarrenSpruce/hue-media-controller) Python project.

## How It Works

```
┌─────────────┐      ┌───────────┐      ┌──────────────────────────────────────┐
│ Hue Dimmer  │──────│ Hue Bridge│──────│         Home Assistant               │
│   Switch    │Zigbee│           │ Hue  │                                      │
└─────────────┘      └───────────┘  API │  ┌────────────┐  ┌───────────────┐   │
                                        │  │ Automations│──│   Scripts     │   │
                                        │  └────────────┘  └──┬────┬────┬──┘   │
                                        └─────────────────────┼────┼────┼──────┘
                                                              │    │    │
                                           ┌──────────────────┘    │    └──────────────┐
                                           │                       │                   │
                                     IR (Broadlink)          HTTP (MXN10)      Network (TV)
                                           │                       │                   │
                                  ┌────────┴────────┐    ┌─────────┴──────┐   ┌────────┴───────┐
                                  │  Broadlink RM   │    │ Cambridge Audio│   │  Philips TV    │
                                  │  (IR Blaster)   │    │    MXN10       │   │  (Android TV)  │
                                  └──┬─────────┬────┘    └────────────────┘   └────────────────┘
                                     │         │
                              ┌──────┘         └──────┐
                              ▼                       ▼
                       ┌────────────┐          ┌─────────────┐
                       │Home Cinema │          │Audio Switch  │
                       │    Amp     │          │              │
                       └────────────┘          └─────────────┘
```

## Integrations Used

| Integration | Entity | Purpose |
|---|---|---|
| Philips Hue | `event.hifi_cinema_button_*` | Dimmer switch button events |
| Broadlink | `remote.ir_universal_remote_hub` | IR commands for cinema amp & audio switch |
| Cambridge Audio | `media_player.mxn10_2e_2` | MXN10 streamer power, volume, source |
| Android TV Remote | `media_player.tpm191e` | TV power on/off (discrete, not toggle) |
| Google Cast | `media_player.65oled865_12` | TV state detection (always accurate) |

## Button Mapping

| Button | Short Press | Long Press / Hold |
|---|---|---|
| **ON** | Cycle mode: Off → Audio → Cinema → Off | Toggle TV on/off |
| **DIM UP** | Volume up (3 steps Audio / 2 IR Cinema) | Volume up (1 step, repeating) |
| **DIM DOWN** | Volume down (3 steps Audio / 2 IR Cinema) | Volume down (1 step, repeating) |
| **OFF** | System off (all devices) | — |

## Modes

- **Off** — everything powered down
- **Audio** — MXN10 streamer on, audio switch set to streamer input
- **Cinema** — TV on, home cinema amp on, audio switch set to TV input

## Files

| File | Purpose |
|---|---|
| `configuration.yaml` | Core config, `input_select` for mode tracking |
| `automations.yaml` | Dimmer button → script mappings |
| `scripts.yaml` | All device control logic (mode switching, volume, power) |
| `scenes.yaml` | (unused, placeholder) |

## Improvements Over Python Version

- **No custom daemon** — runs inside Home Assistant, no separate service to manage
- **Discrete TV control** — network on/off via Android TV Remote (no IR toggle risk)
- **Accurate TV state** — reads Cast integration state instead of guessing
- **Hold-for-volume** — tap for multi-step, hold for gradual volume adjustment
- **Long-press ON** — independently toggle TV without changing mode
