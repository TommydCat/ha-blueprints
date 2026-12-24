# ha-blueprints
Home Assistant Blueprints

These are imported by URL, not through the Marketplace or HACS. Neither one installs blueprints.

## Automation Blueprints

### Motion-Activated Area Lights
`blueprints/automation/motion-area-lights.yaml`

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTommydCat%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fmotion-area-lights.yaml)

Or go to **Settings → Automations & Scenes → Blueprints → Import Blueprint** and paste:
`https://github.com/TommydCat/ha-blueprints/blob/main/blueprints/automation/motion-area-lights.yaml`

Turns on every light in a selected area on motion. When all selected sensors are clear, a timer starts. When the timer finishes, the lights turn off.

| Input | Description | Default |
|---|---|---|
| Lighting Area | Area whose lights are controlled (one area per instance) | — |
| Motion Sensors | One or more `binary_sensor` motion entities (e.g. Arlo) | — |
| Off Timer | A dedicated timer helper (one per instance) | — |
| Time to Remain On | How long the lights stay on after all sensors are clear | 2 min |
| Turn-Off Transition | Fade-out time in seconds | 15 |

You can run several instances with the same sensors as long as each one uses its own area **and its own timer**. Adaptive Lighting still works: lights are turned on with no brightness or color data, so Adaptive Lighting sets those values.

#### Prerequisite: one timer helper per instance

A blueprint can't create helpers, so create a timer for each instance before setting it up:

1. Go to **Settings → Devices & services → Helpers → Create helper → Timer**.
2. **Name:** match the area, e.g. `Motion Lights Basement Hallway` → `timer.motion_lights_basement_hallway`.
3. **Duration:** anything. The blueprint always starts the timer with **Time to Remain On**.
4. **Restore:** turn it **on**, so a running countdown survives a restart.
5. Select it as the **Off Timer** when you create or edit the instance.

Never share a timer between instances. If two instances share one, each will turn off the other's lights.

#### How the timer behaves

| Event | Action |
|---|---|
| Any sensor detects motion | Lights on, **only if** the timer is idle and no lights in the area are on. Otherwise nothing happens |
| All sensors clear | Timer set to **Time to Remain On**, **only if** it has less time left than that (idle counts as zero). A paused timer is left alone |
| Timer finishes | Lights off, if all sensors are clear |
| Home Assistant starts | If the timer is idle, all sensors are clear and lights are on, lights off (covers a timer that expired while HA was down) |

Cancelling the timer (`timer.cancel`) never turns the lights off. Only the `timer.finished` event does.

#### Manual control through the timer

A running timer means "these lights are claimed", so motion won't turn them on, and clearing sensors won't shorten the time. Other automations use this to keep motion out of the way:

- **Lights switched on by hand:** start the timer with a duration longer than **Time to Remain On**, e.g. 2 hours. Motion is ignored, and the lights turn off when the timer finishes.
- **Lights switched off by hand:** start the timer with a hold time, e.g. 10 minutes. Motion won't turn the lights back on until it finishes. When it does, the blueprint sends a harmless turn-off to lights that are already off.

```yaml
- action: timer.start
  target:
    entity_id: timer.upstairs_hallway_motion_activated_area_lights_upstairs_hallway
  data:
    duration: "02:00:00"
```

Lights that are on while the timer is idle (switched on without starting the timer) are left alone on motion. When the sensors clear, the timer still starts and turns them off after **Time to Remain On**.

Other ways to use the timer:

- **Add or remove time:** `timer.change` with a positive or negative `duration`. It can't go past the duration the timer was started with. To extend further, call `timer.start` with a new total.
- **Hold the lights on:** `timer.pause`, then `timer.start` to resume.
- **Check the time left:** use `finishes_at`. The `remaining` attribute doesn't count down while the timer runs.
  ```yaml
  - condition: template
    value_template: >-
      {{ (as_datetime(state_attr('timer.motion_lights_basement_hallway', 'finishes_at')) - now()).total_seconds() > 600 }}
  ```

#### Upgrading from the earlier version

**Off Timer** is a new required input. After re-importing, existing instances fail to load until you create a timer for each one, open the instance, select its timer and save.

To update, re-import the blueprint from the same URL.

## Template Blueprints

### Time of Day
`blueprints/template/time-of-day.yaml`

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTommydCat%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Ftemplate%2Ftime-of-day.yaml)

Combines Morning / Afternoon / Evening / Night binary sensors into one `sensor.time_of_day`. The first sensor that's on wins, in that order. If none are on, it shows the fallback state (`Day`).

Template blueprints are set up in YAML, not the UI. They also don't appear in **Settings → Automations & Scenes → Blueprints** (that list only shows automation and script blueprints), so a missing entry there is normal. To update, re-import from the badge and overwrite the existing file, then reload **Developer Tools → YAML → Template entities**.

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
