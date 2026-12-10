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

## Template Blueprints

### Time of Day
`blueprints/template/time-of-day.yaml`

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTommydCat%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Ftemplate%2Ftime-of-day.yaml)

Combines Morning / Afternoon / Evening / Night binary sensors into one `sensor.time_of_day`. The first sensor that's on wins, in that order. If none are on, it shows the fallback state (`Day`).

Template blueprints are set up in YAML, not the UI:

```yaml
template:
  - use_blueprint:
      path: TommydCat/time-of-day.yaml
      input:
        morning_sensor: binary_sensor.morning
        afternoon_sensor: binary_sensor.afternoon
        evening_sensor: binary_sensor.evening
        night_sensor: binary_sensor.night
    name: Time of Day
    unique_id: time_of_day_sensor
```

#### Prerequisite: period sensors

A blueprint can't create the period sensors, so set them up as **Times of the Day** helpers (**Settings → Devices & services → Helpers → Create helper → Times of the Day**):

| Name | On time | Off time |
|---|---|---|
| Morning | 06:00 | 12:00 |
| Afternoon | 12:00 | 18:00 |
| Evening | 18:00 | 21:30 |
| Night | 21:30 | 06:00 |

- Each sensor is on from its On time up to, but not including, its Off time, so back-to-back ranges have no gaps or overlaps. Night continues past midnight.
- These times are fixed. The UI helper can't use sunrise or sunset.
- With all 24 hours covered, the fallback state (`Day`) only appears if a sensor is unavailable.
- If you name the helpers exactly as above, their entity IDs match the blueprint defaults (`binary_sensor.morning` and so on).
