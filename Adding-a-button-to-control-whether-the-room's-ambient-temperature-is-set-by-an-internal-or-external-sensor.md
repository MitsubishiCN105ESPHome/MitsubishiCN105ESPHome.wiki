Imagine you have a temperature sensor named `sensor.meter_a2ad` and an input button created in home assistant input sensors.
You want the button to activate or deactivate the heatpump external temperature sensor.
If the button is ON we want to set the room temperature with the external `sensor.meter_a2ad` sensor.
If the button is OFF we want to set the room temperature with the internal heatpump temperature sensor.
You can use an automation in home assistant this way:

```yaml
alias: External or Internal Sensor ?
description: >-
  Automation to manage heatpump room temperature with external or internal sensor
trigger:
  - platform: state
    entity_id:
      - sensor.meter_a2ad
    id: meter_a2ad_changed
  - platform: state
    entity_id:
      - input_boolean.utiliser_la_sonde_de_cdeg_externe
    to: null
    id: button_state_changed
condition: []
action:
  - choose:
      - conditions:
          - condition: state
            entity_id: input_boolean.utiliser_la_sonde_de_cdeg_externe
            state: "on"
        sequence:
          - service: esphome.hp_sejour_set_remote_temperature
            data:
              temperature: "{{states('sensor.meter_a2ad')}}"
      - conditions:
          - condition: state
            entity_id: input_boolean.utiliser_la_sonde_de_cdeg_externe
            state: "off"
          - condition: trigger
            id:
              - button_state_changed
        sequence:
          - service: esphome.hp_sejour_use_internal_temperature
            data: {}
mode: single
```