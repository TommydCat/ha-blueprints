# ha-blueprints
Home Assistant Blueprints

These are imported by URL, not through the Marketplace or HACS. Neither one installs blueprints.

## Automation Blueprints

### Motion-Activated Area Lights
`blueprints/automation/motion-area-lights.yaml`

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTommydCat%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fmotion-area-lights.yaml)

Or go to **Settings → Automations & Scenes → Blueprints → Import Blueprint** and paste:
`https://github.com/TommydCat/ha-blueprints/blob/main/blueprints/automation/motion-area-lights.yaml`

Turns on every light in a selected area on motion, and turns them off after all selected sensors have been clear for a set time.

| Input | Description | Default |
|---|---|---|
| Lighting Area | Area whose lights are controlled (one area per instance) | — |
| Motion Sensors | One or more `binary_sensor` motion entities (e.g. Arlo) | — |
| Time to Remain On | How long all sensors must be clear before turning off | 2 min |
| Turn-Off Transition | Fade-out time in seconds | 15 |

You can run several instances with the same sensors as long as each one uses its own area. Adaptive Lighting still works: lights are turned on with no brightness or color data, so Adaptive Lighting sets those values.

To update, re-import the blueprint from the same URL.
