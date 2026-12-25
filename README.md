# ha-blueprints
Home Assistant Blueprints

These are imported by URL, not through the Marketplace or HACS. Neither one installs blueprints.

## Automation Blueprints

When you save an automation from a blueprint, the name field starts with the blueprint's name. Add the area, e.g. **Motion Lights – Living Room**, and set the **Area** field in the same dialog. Name it right at the first save: the automation's entity ID comes from that first name, and later renames don't change it.

#### Setting up a room

Each room uses up to four automations, all sharing the room's timer helper:

| Automation | Needed when | Per room |
|---|---|---|
| **Motion Lights** | The room has motion sensors | One |
| **Switch Scenes** | The room has Zooz or Inovelli switches | One (one per set of bulbs, if switches control different bulbs) |
| **Inovelli LED Sync** | The room has Inovelli dimmers | One per set of bulbs |
| **Switch LED Status** | You want LED feedback for debugging | One |

They're separate on purpose. LED Sync restarts on every brightness change so it sends one update per hold-to-dim; LED Status queues so no event is dropped. Merged, one would lose updates or flood Z-Wave, and Adaptive Lighting's frequent adjustments would push the status runs out of the trace history.

**Order:**
1. Create the timer helper (Restore on).
2. Apply the **Recommended device settings** (bulbs on first). If Motion Lights will use **Lighting Area** instead of **Lights**, also take each switch out of the room's area (see **Before you set it up**).
3. Create **Motion Lights**, then **Switch Scenes**, then turn off the room's old automations.
4. Add **Inovelli LED Sync**, after the 20% test in its section.
5. Add **Switch LED Status** last.

**Test checklist:**

| Test | Expected |
|---|---|
| Walk in, then leave | Lights on together, at Adaptive Lighting's brightness and color (not their last setting); off about 2 minutes after the sensors clear. LED Status: blue, then orange |
| Press up | Up Scene; timer shows about 2 hours; walking past changes nothing. LED Status: green |
| Press down | Lights off; timer shows about 10 minutes; walking past keeps them off. LED Status: red |
| Hold up / hold down | Ramp stops within one step of letting go; never turns off at the bottom |
| Inovelli auxiliary press | Event shows `property_key: '003'`; hallway scene runs and the hallway timer starts |
| Dimmer level after a change | LED bar matches the bulbs within about 2 seconds |
| LED Status flash during a brightness change | Watch whether the level update cuts the flash short. If it does, report it: LED Sync can be made to wait for the flash |

If something's off, the automation's **Traces** and the logbook entries from **Switch LED Status** are the first places to look.

### Motion Lights
`blueprints/automation/motion-area-lights.yaml`

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTommydCat%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fmotion-area-lights.yaml)

Or go to **Settings → Automations & Scenes → Blueprints → Import Blueprint** and paste:
`https://github.com/TommydCat/ha-blueprints/blob/main/blueprints/automation/motion-area-lights.yaml`

Turns on the selected lights (or every light in a selected area) on motion. When all selected sensors are clear, a timer starts. When the timer finishes, the lights turn off.

| Input | Description | Default |
|---|---|---|
| Lights | Lights or light groups to control, e.g. a Hue room group. Recommended | — |
| Lighting Area | Used only when **Lights** is empty: every light in the area is controlled | — |
| Motion Sensors | One or more `binary_sensor` motion entities (e.g. Arlo) | — |
| Off Timer | A dedicated timer helper (one per instance) | — |
| Time to Remain On | How long the lights stay on after all sensors are clear | 2 min |
| Turn-Off Transition | Fade-out time in seconds | 15 |
| Night Mode | Optional: periods, Time of Day sensor, and a scene or brightness for motion at night | Off |
| Dim Before Off | Optional: warning time and brightness before the lights turn off | Off |

You can run several instances with the same sensors as long as each one controls its own lights **and uses its own timer**. Adaptive Lighting still works: lights are turned on with no brightness or color data, so Adaptive Lighting sets those values.

**Lights vs. Lighting Area:**
- **Lights (recommended):** pick the room's Hue group, e.g. `light.livingroom`. Each change is one group command, so the bulbs change together. Only the picked lights are touched, so switches can stay in the room's area. "Are any lights on" checks and the dim-before-off snapshot look at the bulbs inside the group, so a restore puts each bulb back at its own level.
- **Lighting Area:** every light entity in the area gets its own command (bulbs may come on one after another), and any switch entities in the area are included. Use it only when there's no group. Instances made before **Lights** existed keep using their area until you set **Lights**.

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

#### Night Mode

During the selected **Night Periods** (from the Time of Day sensor), motion turns the lights on with the **Night Scene**, or at **Night Brightness** (default 10%) if no scene is set. Outside those periods, lights turn on plainly so Adaptive Lighting sets them. Leave **Night Periods** empty to turn it off. Requires the **Time of Day** template blueprint below.

#### Dim Before Off

With **Warning Time** above 0, the lights dim to **Warning Brightness** (default 30%) when the timer finishes, instead of turning straight off. Lights already dimmer than that are left alone.

| During the warning | Result |
|---|---|
| Motion | Lights go back to how they were (saved in a snapshot scene, `scene.motion_dim_<timer name>`), and the timer restarts when the sensors clear |
| A switch starts the timer | The warning ends and the switch's choice stands |
| Nothing | Lights turn off with **Turn-Off Transition** |

Recommended: 20–30 seconds. It helps most with slow-to-report sensors like Arlo cameras.

**Adaptive Lighting:** Night Mode and the dim warning both set brightness directly. If Adaptive Lighting's *take over control* is on, it may treat those lights as manually controlled until they're turned off, at which point it resets.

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

**Night Mode** and **Dim Before Off** are optional and off by default, so existing instances behave the same after re-importing until you turn them on.

To update, re-import the blueprint from the same URL.

### Switch Scenes
`blueprints/automation/zwave-smart-bulb-switch.yaml`

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTommydCat%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fzwave-smart-bulb-switch.yaml)

Uses Zooz or Inovelli Z-Wave switches in smart-bulb mode to control smart bulbs, and starts the area's **Motion Lights** timer so motion leaves manually set lights alone. One instance can cover every switch that controls the same bulbs. With **Switch Type** on **Auto-detect** (the default), they can be a mix of models: each press is mapped using the switch's manufacturer and model. Expected models: Inovelli VZW31-SN, Zooz ZEN72, Zooz ZEN32 (button mappings confirmed from existing automations; auto-detect not yet tested). Use separate instances only when switches control different bulbs, or when you want different scenes per switch.

| Input | Description | Default |
|---|---|---|
| Switches | One or more Z-Wave switches controlling the same bulbs | — |
| Switch Type | Auto-detect, Zooz paddle/dimmer, Inovelli, or Zooz scene controller (ZEN32) | Auto-detect |
| ZEN32 Main Button | ZEN32 only: which button is the main one (5 = large button). The others are auxiliary buttons | 5 |
| Bulbs | The smart bulbs or bulb group to control (not the switches' own entities) | — |
| Up Scene | Optional scene for a single up press | — |
| Skip Up Scene When Bright | Leave the lights alone on an up press if any are above ~47% | On |
| Area Timer | The Off Timer of this area's motion instance | — |
| Manual-On Hold | Timer length after turning on or adjusting at a switch (0 cancels the timer) | 2 h |
| Manual-Off Hold | Timer length after turning off at a switch (0 cancels the timer). Only this area's timer is set, so other areas' motion (e.g. the hallway) keeps working. For bedrooms, use a bedtime-length hold like 8 h | 10 min |
| Multi-Tap Scenes | Optional scenes for up ×2–×5 and down ×2–×5 | — |
| Show Auxiliary Buttons | Two toggles that show the **Inovelli Auxiliary Button** and **ZEN32 Auxiliary Buttons 1–4** sections. Hidden sections are ignored | Off |
| Inovelli Auxiliary Button | The small button Inovelli calls the config button: scenes for ×1–×5, an optional timer for the area they control, and custom actions | — |
| ZEN32 Auxiliary Buttons 1–4 | Per button: scenes for ×1–×5 and custom actions. Scenes start this instance's Area Timer | — |
| Hold to Dim and Brighten | Step size, step interval (each step fades over the whole interval) and minimum brightness while a paddle is held. Never turns the lights off | 20%, 1000 ms, 5% |

Requires Home Assistant **2026.11** or later, for the **Show Auxiliary Buttons** toggles. Rooms with only paddle switches can leave both toggles off, and the extra button sections stay hidden.

#### Before you set it up

1. **If Motion Lights uses Lighting Area, take the switch out of the room's area.** Skip this if Motion Lights uses **Lights** (a group): it then never touches the switch. With an area, Motion Lights acts on every light in it, including a switch's own light entity. LED Sync keeps that entity at 1%, so it always looks "on" and motion would be ignored, and area-wide turn-offs would reach the switch. Either:
   - **Unassign the switch device** (**Settings → Devices & services → Devices**, open the switch, clear its area). Its entities go with it, as long as none has its own area set. If one does, open that entity's settings and turn **Use device area** back on.
   - **Or** keep the device in the room and give just its light entity a different area (e.g. "Switch Loads"). Clearing only the entity's area isn't enough, because it then takes the device's area.

   Check with `{{ area_entities('living_room') | select('match','light[.]') | list }}` in **Developer Tools → Template**: only bulbs and bulb groups should be listed.
2. **Apply the recommended device settings** below. The blueprint doesn't keep the loads powered; the switches' own settings do.
3. **Check the paddle mapping.** In **Developer Tools → Events**, listen for `zwave_js_value_notification` and press each paddle. `property_key` is the scene number and `value_raw` is the press type (0 = press, 1 = release, 2 = hold, 3–6 = 2×–5×). Zooz paddles and dimmers use `001` = up and `002` = down, and send a release after a hold (confirmed). Inovelli uses `001` = down and `002` = up, and also sends a release after a hold (confirmed). The auxiliary (config) button is expected to be `003` (not yet confirmed).

#### Recommended device settings

Set these on each switch's device page (**Configure**) before deploying. They're listed by name because parameter numbers vary by firmware; match on the name and description shown. **Turn the bulbs on first**: once control of the load is disabled, it stays in its current state.

**Inovelli VZW31-SN (dimmer)**

| Setting | Value | Why |
|---|---|---|
| Smart Bulb Mode | Enabled | Output stays at full power. The dimmer's level only drives the LED bar |
| Local Protection | Enabled | The paddle doesn't change the load; presses still send scene events |
| Remote Protection | **Disabled** | **Inovelli LED Sync** sets the dimmer's level over Z-Wave. Smart Bulb Mode keeps the bulbs at full power regardless. Enable it only if you don't use LED sync on this switch |
| Power and energy reports (active power, periodic power & energy, energy) | 0 / disabled | Nothing uses them; less Z-Wave traffic |
| Button Press Delay | Default, not 0 | 0 disables multi-tap (×2–×5) |

**Zooz ZEN72 (dimmer)**

| Setting | Value | Why |
|---|---|---|
| Smart bulb mode / paddle control | The option that disables **both** paddle and Z-Wave control of the load | Load stays on; presses still send scene events |
| Scene control | Enabled | Required for paddle press events |
| State after power failure | On | The bulbs come back powered after an outage |

**Zooz ZEN32 (scene controller)**

| Setting | Value | Why |
|---|---|---|
| Relay control | The option that disables **both** physical and Z-Wave control | The main button doesn't toggle its relay; presses still send scene events |
| Relay state after power failure | On | The bulbs come back powered after an outage |

#### What each press does

| Press | Lights | Area timer |
|---|---|---|
| Up | Up Scene (skipped if the lights are already above ~47%, unless **Skip Up Scene When Bright** is off), or plain on so Adaptive Lighting sets them | Manual-On Hold |
| Down | Off | Manual-Off Hold |
| Hold up / hold down | Brighten up to 100% / dim down to **Minimum Brightness** in steps until released. Only lights that are on are changed (holding up with all off brings them up from the minimum). Never turns the lights off | Manual-On Hold |
| Up ×2 | Up ×2 scene, or full brightness | Manual-On Hold |
| Up ×3–×5, Down ×2–×5 | The matching scene, if set | Manual-On Hold, if a scene is set |
| Inovelli auxiliary ×1–×5, hold | The matching auxiliary scene, then any custom actions | **Auxiliary Area Timer** set to Manual-On Hold, if a scene ran and a timer is set. This switch's own Area Timer is untouched |
| ZEN32 auxiliary buttons 1–4: ×1–×5, hold | The matching button scene, then any custom actions | Manual-On Hold, if a scene ran |

**Inovelli auxiliary button** (Inovelli calls it the config button): turn on **Show Auxiliary Button (Inovelli)** to show its settings. It's separate from the paddles, so it can control another area, like a hallway. Pick that area's scenes and set **Auxiliary Area Timer** to that area's motion timer. Motion there then leaves the scene alone. For anything else, use **Auxiliary Custom Actions**: they run on every auxiliary press, and `button_taps` tells you which one (1–5 for presses, 0 for a hold). Custom actions don't start any timer themselves. For example, hold to turn the hallway off and keep motion out for 10 minutes:

```yaml
- choose:
    - conditions: "{{ button_taps == 0 }}"
      sequence:
        - action: light.turn_off
          target:
            area_id: upstairs_hallway
        - action: timer.start
          target:
            entity_id: timer.upstairs_hallway_motion_activated_area_lights_upstairs_hallway
          data:
            duration: "00:10:00"
```

**Zooz scene controller (ZEN32):** for the main button (**ZEN32 Main Button**, default 5):

| Press | Lights | Area timer |
|---|---|---|
| Press, lights off | Up Scene, or plain on | Manual-On Hold |
| Press, lights on | Brighten one step (Hold to Dim and Brighten step size), up to 100% | Manual-On Hold |
| Hold | Off | Manual-Off Hold |
| ×2–×5 | The **Up ×2–×5** scenes | Manual-On Hold, if a scene is set |

Turn on **Show Auxiliary Buttons 1–4 (ZEN32)** to give the small buttons their own scenes. Each has ×1–×5 scenes and custom actions (`button_taps` is 1–5 for presses, 0 for a hold). Their scenes start the same Area Timer as the main button, so the room's motion instance turns everything off together. A hold only runs custom actions, so you can use it to turn off just that button's group:

```yaml
- if: "{{ button_taps == 0 }}"
  then:
    - action: light.turn_off
      target:
        entity_id: light.kitchen_cans
```

#### Example: kitchen

One instance using `timer.kitchen_motion_activated_area_lights_kitchen`:

| Setting | Value |
|---|---|
| Switches | The three ZEN72 dimmers and both ZEN32s |
| Switch Type | Auto-detect (ZEN32 Main Button: 5) |
| Show Auxiliary Buttons 1–4 (ZEN32) | On |
| Bulbs | `light.kitchen` (the supergroup of all four groups) |
| Up Scene | `scene.kitchen_bright` |
| Up ×2–×5 | `kitchen_natural_light`, `kitchen_energize_2`, `kitchen_relax`, `kitchen_nightlight` |
| ZEN32 Auxiliary Buttons 1–4 | The ceiling can, undercounter strip, island and dining table scenes |

In one instance, the dimmers' up ×2–×5 also get these scenes (the old automation only gave them to the ZEN32s). If you don't want that, use two instances instead: one with the dimmers and no multi-tap scenes, one with the ZEN32s, both on the same area timer.

Disable the old **Kitchen Scenes** automation once this is running, or both will act on each press.

#### Example: living room

One instance, using the living room's area timer:

| Setting | Value |
|---|---|
| Switches | The Inovelli switch |
| Switch Type | Auto-detect (or Inovelli) |
| Bulbs | `light.livingroom` |
| Up Scene | `scene.livingroom_concentrate` |
| Skip Up Scene When Bright | Off (an up press always applies the scene) |
| Up ×2–×5 | `livingroom_natural_light`, `livingroom_energize`, `livingroom_relax`, `livingroom_nightlight` |
| Show Auxiliary Button (Inovelli) | On, with the hallway scenes and **Auxiliary Area Timer** set to the hallway's motion timer |

Disable the old **Livingroom Scenes** automation once this is running.

The blueprint reacts only to physical paddle presses (Z-Wave Central Scene events), so lights turned on by motion never count as a manual press. Dimming or scenes may make Adaptive Lighting treat the bulbs as manually controlled until they're turned off.

### Inovelli LED Sync
`blueprints/automation/inovelli-led-sync.yaml`

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTommydCat%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Finovelli-led-sync.yaml)

In smart-bulb mode, an Inovelli dimmer's LED bar shows the dimmer's own level, not the bulbs'. This blueprint sets the dimmer's level to match the bulbs, so the bar shows their real brightness. Use one instance per set of bulbs. It's separate from **Switch Scenes** so bulb changes can't interrupt hold-to-dim.

| Input | Description | Default |
|---|---|---|
| Inovelli Dimmer Entities | The dimmers' own light entities. Requires Smart Bulb Mode on and Remote Protection off (see Recommended device settings) | — |
| Bulbs | Bulbs or bulb groups to mirror | — |
| Brightness to Show | Brightest bulb, or average of bulbs that are on | Brightest |
| LED Level When Bulbs Are Off | 0 leaves the bar as is; 1–10 shows a minimal bar | 1% |
| Minimum Change | Skip smaller changes to limit Z-Wave traffic | 3% |

- **Never turns the dimmer off.** When the bulbs are off, it shows the minimal level instead, so the circuit stays powered.
- **Debounced:** it waits 1.5 seconds after the last change, so hold-to-dim sends one update, not one per step.
- **On/off-only switches are skipped.** They have no level to show.

**Test before using it:** in **Developer Tools → Actions**, run `light.turn_on` on the dimmer's entity with `brightness_pct: 20` while watching a bulb on that circuit. The bulb must stay at full power. If it dims or flickers, smart-bulb mode isn't on, and this blueprint must not be used on that switch.

### Switch LED Status
`blueprints/automation/switch-led-status.yaml`

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTommydCat%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fswitch-led-status.yaml)

Flashes a color on Inovelli LED bars (and optionally sets the ZEN32 main button's LED) when something happens, so you can see what the other blueprints just did. Use one instance per area.

| Event | Source | Default color |
|---|---|---|
| Manual On | Switch Scenes (any press that starts Manual-On Hold) | Green |
| Manual Off | Switch Scenes (any press that starts Manual-Off Hold) | Red |
| Motion On | Motion Lights turned the lights on | Blue |
| Timer Off | Motion Lights turned the lights off when the timer finished | Orange |
| Sunrise Start | Dawn (sun rises above −6°) | Pink |
| Sunrise Finish | Sunrise | Yellow |
| Sunset Start | Sunset | Violet |
| Sunset Finish | Dusk (sun drops below −6°) | White |
| Custom 1–3 | An entity of your choice changes to a state of your choice | Cyan, yellow, violet |

Set any color to **None** to skip that event. Manual and motion events are shown only for the instance's **Area Timer**, so each room's switches show that room's events.

| Input | Description | Default |
|---|---|---|
| Inovelli Switches | Switches whose LED bar shows the events | — |
| ZEN32 Scene Controllers | Optional: ZEN32s whose main button LED shows the last event | — |
| Area Timer | The Motion Lights timer to watch for manual/motion events | — |
| Event Colors | A color per event, or None | See above |
| Show Custom Events | Shows three entity/state/color slots | Off |
| Display | Inovelli effect, duration and LED brightness; parameter 99 byte order; ZEN32 color parameter; logbook | Slow blink, 5 s, 50% |

**How it's shown:**
- **Inovelli:** a temporary LED bar notification (parameter 99). It ends after **Duration** and the bar goes back to normal, so it doesn't interfere with **Inovelli LED Sync**.
- **ZEN32:** the main button's LED changes color and stays until the next event. It only has white, blue, green and red, so similar colors share one (e.g. orange and pink show red). Set the main button's LED indicator mode to always on to see it.
- **Logbook:** each event shown is also logged as **Switch LED Status**, e.g. `motion_on → blue (timer.living_room_...)`.

**How the events get here:** Motion Lights and Switch Scenes now fire a `ha_blueprints_lights` event with `kind`, `timer` and (for Motion Lights) `area`. You can watch it in **Developer Tools → Events** or use it in your own automations.

**Check on first use (not yet verified on your devices):**
- **Inovelli byte order:** Inovelli's community and printed manual disagree on parameter 99's byte order for the VZW31-SN. If colors come out wrong or the notification lasts far too long, switch **Parameter 99 Byte Order**.
- **Inovelli LED brightness range:** if the bar is far too bright or dim, the switch may expect 0–10 instead of 0–100.
- **ZEN32 color parameter:** confirm the parameter number for the main button's LED color on the ZEN32's **Configure** page (default 6) before adding ZEN32s.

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
- **Moving from YAML `tod` sensors:** remove the old sensors from `configuration.yaml`, restart, and delete any leftover unavailable entities (**Settings → Devices & services → Entities**) **before** creating the helpers. Otherwise the helpers get `_2` entity IDs and Time of Day watches the leftovers, showing `Day`.
