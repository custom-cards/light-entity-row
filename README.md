# Light Entity Row

[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=custom-cards&repository=light-entity-row&category=plugin)

<!-- ha-marketplace:exclude-start -->

## Installation

Since Home Assistant 2026.11, HACS ships with Home Assistant as the **Marketplace** (Settings > Marketplace). It installs the card and registers the dashboard resource for you.

1. Open **Settings** > **Marketplace** (or HACS on an older version).
2. Search for **light-entity-row** and select it.
3. Select **Download**, then reload your browser.

### Manual

1. Download `light-entity-row.js` from the latest release.
2. Copy it to `<config>/www/light-entity-row.js`.
3. Add a resource entry in your dashboard settings:

```yaml
resources:
  - url: /local/light-entity-row.js
    type: module
```

<!-- ha-marketplace:exclude-end -->

## Usage

For use in an `entites` card. You can specify an array of extra
buttons to add with an `name` and `service_data` to send to
`light.turn_on` for the supplied entity. If not supplied, only the
temperature buttons show up.

```
- type: entities
  title: Lights
  entities:
    - type: "custom:light-entity-row"
      entity: light.lamp
      icon: mdi:lamp  # optional
      name: Lamp      # optional
    - type: "custom:light-entity-row"
      entity: light.color_lamp
      showColorPicker: true # shows color picker if supported
      showColorSliders: true # shows hue/saturation sliders if supported
    - type: "custom:light-entity-row"
      entity: light.lamp_with_buttons
      buttons:        # optional
        - name: Red
          service_data:
            color_name: red
        - name: Blue
          service_data:
            color_name: blue
```

