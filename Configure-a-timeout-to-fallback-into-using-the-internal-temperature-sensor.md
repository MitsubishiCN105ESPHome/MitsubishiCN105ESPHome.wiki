Caution: this is not compatible with the way to manage internal or external sensor described in [this page](https://github.com/echavet/MitsubishiCN105ESPHome/wiki/Adding-a-button-to-control-whether-the-room's-ambient-temperature-is-set-by-an-internal-or-external-sensor).

First, import a home assistant temperature sensor:

```yaml
  - platform: homeassistant
    id: ha_cdeg_sejour_et_cuisine
    entity_id: sensor.cdeg_sejour_et_cuisine
    internal: true
    on_value:
      then:
        - lambda: |-
            id(use_your_heatpump_id).set_remote_temperature(x);
```
or define a physical sensor:

```yaml
sensor:
  - platform: pvvx_mithermometer
    mac_address: "A4:C1:38:XX:XX:XX"
    temperature:
      name: Thermometer
      id: temperature
      device_class: temperature
      state_class: measurement
      filters:
        throttle_average: 90s
      on_value:
        then:
          - lambda: 'id(use_your_heatpump_id).set_remote_temperature(x);'
```

Then just configure the climate component to fallback using internal temperature sensor if no external update is done for a given period. Here we use a 30 minutes timeout.

```yaml
uart:
  id: HP_UART
  baud_rate: 2400
  tx_pin: GPIO17
  rx_pin: GPIO16

climate:
  - platform: cn105  
    name: ${friendly_name}
    id: "use_your_heatpump_id"
    remote_temperature_timeout: 30min
    update_interval: 10s 
```
