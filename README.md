# ha-blueprints
Home Assistant Blueprints

## Automation Blueprints

### Motion-Activated Area Lights
`automation/motion-area-lights.yaml`

Turns on every light in a selected area on motion, and turns them off after all selected sensors have been clear for a set time.

| Input | Description | Default |
|---|---|---|
| Lighting Area | Area whose lights are controlled (one area per instance) | — |
| Motion Sensors | One or more `binary_sensor` motion entities (e.g. Arlo) | — |
| Time to Remain On | How long all sensors must be clear before turning off | 2 min |
| Turn-Off Transition | Fade-out time in seconds | 15 |

You can run several instances with the same sensors as long as each one uses its own area. Adaptive Lighting still works: lights are turned on with no brightness or color data, so Adaptive Lighting sets those values.
