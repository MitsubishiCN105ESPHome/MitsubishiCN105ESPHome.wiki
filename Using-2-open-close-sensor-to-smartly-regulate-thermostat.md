We have a heat pump located in a corridor that opens into two different rooms. We don't want the heat pump to regulate based on the temperature sensor in a closed room.
So we use 2 open/close door sensors. And of course 2 temperature sensors:

```yaml
alias: "Rooms heatpump : Smart Update Temperature "
description: Update °C Chambres to esphome.hpchambres_set_remote_temperature
trigger:
  - platform: state
    entity_id:
      - binary_sensor.0x00124b002890b25e_contact
    for:
      minutes: 1
  - platform: state
    entity_id:
      - binary_sensor.0x00124b00288fd2be_contact
    for:
      minutes: 1
  - platform: state
    entity_id:
      - sensor.0x30fb10fffe6e6587_temperature
  - platform: state
    entity_id:
      - sensor.0x30fb10fffe77b468_temperature
  - platform: time_pattern
    seconds: "00"
condition: []
action:
  - choose:
      - conditions:
          - condition: state
            entity_id: binary_sensor.0x00124b002890b25e_contact
            state: "on"
            for:
              minutes: 1
          - condition: state
            entity_id: binary_sensor.0x00124b00288fd2be_contact
            state: "on"
            for:
              minutes: 1
        sequence:
          - service: esphome.hpchambres_set_remote_temperature
            data:
              temperature: "{{ states('sensor.cdeg_ch_dorian_et_emmy') }}"
      - conditions:
          - condition: state
            entity_id: binary_sensor.0x00124b002890b25e_contact
            state: "on"
            for:
              minutes: 1
          - condition: state
            entity_id: binary_sensor.0x00124b00288fd2be_contact
            state: "off"
        sequence:
          - service: esphome.hpchambres_set_remote_temperature
            data:
              temperature: "{{ states('sensor.0x30fb10fffe6e6587_temperature') }}"
      - conditions:
          - condition: state
            entity_id: binary_sensor.0x00124b00288fd2be_contact
            state: "on"
            for:
              minutes: 1
          - condition: state
            entity_id: binary_sensor.0x00124b002890b25e_contact
            state: "off"
        sequence:
          - service: esphome.hpchambres_set_remote_temperature
            data:
              temperature: "{{ states('sensor.0x30fb10fffe77b468_temperature') }}"
      - conditions:
          - condition: state
            entity_id: binary_sensor.0x00124b002890b25e_contact
            state: "off"
          - condition: state
            entity_id: binary_sensor.0x00124b00288fd2be_contact
            state: "off"
        sequence:
          - service: esphome.hpchambres_set_remote_temperature
            data:
              temperature: 0
mode: single
```