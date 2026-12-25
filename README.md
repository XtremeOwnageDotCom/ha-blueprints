# ha-blueprints

Home Assistant blueprints.

## Automations

### Zooz ZEN35 Scene Controller - bind buttons to lights

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FXtremeOwnageDotCom%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fzooz_zen35_scene_controller.yaml)

[`blueprints/automation/zooz_zen35_scene_controller.yaml`](blueprints/automation/zooz_zen35_scene_controller.yaml)

Binds each ZEN35 scene button to one or more lights or switches. A single press toggles them as a group. The LEDs on buttons 1-4 mirror the bound lights, and every button has optional 2x, 3x, hold and release actions.

Scenes are matched on the Central Scene `property_key` (`001`-`006`) rather than the label, because Z-Wave JS renamed the labels from `Scene 00N` to `Button N`.

Adapted from [gregmac's ZEN32 blueprint](https://github.com/gregmac/HomeAssistant-ZoozBlueprints).

### Heat Circulation Fan - circulate fireplace heat

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FXtremeOwnageDotCom%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fheat_circulation_fan.yaml)

[`blueprints/automation/heat_circulation_fan.yaml`](blueprints/automation/heat_circulation_fan.yaml)

Sets a thermostat's fan to a circulation mode while one room is above a temperature and, optionally, the spread between the warmest and coldest rooms is above a threshold. Sets it back to the normal fan mode when the room or the spread drops below separate, lower thresholds, when the thermostat leaves the allowed HVAC modes, or when the optional enabled helper turns off. Fan modes other than the two configured ones are left alone, so a mode set by hand stays.
