# Daires Hass Cards

A collection of custom Lovelace cards for Home Assistant with a consistent visual style.

## Cards

| Card | Description |
|---|---|
| [Doorbell card](https://github.com/dairefinn/daires-hass-cards.doorbell-card) | Camera feed + doorbell and motion sensor status |
| [Light card](https://github.com/dairefinn/daires-hass-cards.light-card) | Single light or multi-light list with brightness |
| [Line graph card](https://github.com/dairefinn/daires-hass-cards.line-graph-card) | Historical line graph from entity history |
| [Presence card](https://github.com/dairefinn/daires-hass-cards.presence-card) | Person/device tracker with avatars |
| [Radial card](https://github.com/dairefinn/daires-hass-cards.radial-card) | Circular progress ring for numeric sensors |
| [Speaker card](https://github.com/dairefinn/daires-hass-cards.speaker-card) | Media player with playback controls |
| [Stacked bar card](https://github.com/dairefinn/daires-hass-cards.stacked-bar-card) | Time-series stacked bar chart for multiple entities |
| [Waste card](https://github.com/dairefinn/daires-hass-cards.waste-card) | Waste collection schedule and next collection day |

## Installation

### HACS (recommended)

1. In Home Assistant, go to **HACS → Frontend → ⋮ → Custom repositories**
2. Add this repository URL and set the category to **Lovelace**
3. Download the cards you want and restart Home Assistant

### Manual

Copy the relevant `.js` file to `config/www/` and add it as a Lovelace resource:

- **Settings → Dashboards → Resources → Add Resource**
- URL: `/local/<card-name>.js`
- Type: `JavaScript module`

## Interactions

All cards support a shared `interactions` config option for wiring up tap, hold, and double-tap behaviour.

```yaml
interactions:
  - trigger: tap          # tap | hold | double_tap  (default: tap)
    action: more-info     # more-info | toggle | call-service | navigate | url | none
```

**Action reference:**

| Action | Extra fields | Description |
|---|---|---|
| `more-info` | `entity` (optional) | Open the HA more-info dialog |
| `toggle` | `entity` (optional) | Toggle the entity |
| `call-service` | `service`, `service_data` | Call any HA service (`service` is `domain.service` format) |
| `navigate` | `path` | Navigate to a Lovelace path |
| `url` | `url`, `target` | Open a URL (`target` defaults to `_blank`) |
| `none` | — | Explicit no-op |

When `entity` is omitted from `more-info` or `toggle`, it falls back to the card's primary entity. Multiple interactions on one card are supported — one entry per trigger.

**Example:**
```yaml
type: custom:daires-hass-cards-doorbell-card
camera: camera.front_door
doorbell: binary_sensor.front_doorbell
interactions:
  - trigger: tap
    action: more-info
    entity: camera.front_door
  - trigger: hold
    action: navigate
    path: /lovelace/cameras
```

## Design

All cards follow a consistent visual system:

- **Typography:** inherits from Home Assistant; 14 px/500 titles, 22 px/600 values, 13 px/400 labels
- **Colours:** HA CSS variables (`--primary-color`, `--primary-text-color`, etc.) with hex fallbacks
- **Spacing:** 16 px card padding, 12 px gaps, 12 px border radius
- **Motion:** `0.6s ease` transitions on animated values
