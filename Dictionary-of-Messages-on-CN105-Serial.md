# Byte 1

| Direction  | Byte | Meaning |
| ------------- | ------------- | ------------- |
| From Kumo  |  42  | |
| From Pump  |  62  | |
| From Kumo  |  41  | |
| From Pump  |  61  | |

# Byte 5
| Value  | Command |
| ------------- | ------------- |
| 0x01  | related to heat/cool I think |
| 0x02  | settings  |
| 0x03  | room temperature  |
| 0x04  | unknown |
| 0x05  | timer |
| 0x06  | status |
| 0x07  | unknown |
| 0x08  | unknown |
| 0x09  | power  |
| 0x10  | unknown  |
| 0x20  |  extra settings group 1 |
| 0x21  |  extra settings group 2 |
| 0x22  |  extra settings group 3 |
| 0x1F  |  extra settings group 4 |

the extra settings group X are my name, I have no idea what is happening in them as I can only seem some of the info in the json or app.

***

extra settings that are available on my testing unit (I got this by setting them in the kumo app and seeing what changed in the json) but I am not sure how much the device pays attention to them. Still not finding the way to change the deadband :(

* 1 = power on after failure 
* 3 =
* 4 =
* 5 = auto energy save
* 7 = filter_alerts (never seen this work)
* 8 = Auto Fan (speed setting)
* 9 = pla_outlets
* 10 = filter_type
* 11 = pressure2
* 12 = 
* 13 = humidifier
* 15 = frost_temp
* 16 = humidifier_modifier
* 17 = defrost control
* 23 = electric_heater1
* 24 = heating_offset - Heating Mode Temperature Offset 
* 25 = thermal_off1 (seems to get to the same thing as the cool / heat fan - might be the right want to set)
* 27 = thermal_off2 (seems to get to the same thing as the cool / heat fan - might be the right want to set)

what is in the json

    restart_after_outage: 0
    vent_air: 0
    voltage: 0
    energy_save: 0
    filter_alerts: 0
    auto_fan: 0
    pla_outlets: 0
    filter_type: 0
    frost_temp: 0
    defrost: 0
    oscillate: 0
    heating_offset: 0
    thermal_off1: 0
    thermal_off2: 0
    pressure1: 0
    pressure2: 0
    electric_heater1: 0
    electric_heater2: 0
    humidifier: 0
    humidifier_modifier: 0

see: https://www.rfwel.com/downloads/MRCH1.pdf - but not all of them are the same!

***


New Info (I think)
--



    name	type	hex
    Fromd Kumo Str	message	FC 41 01 30 10 01 07 00 01 01 00 00 00 00 00 00 00 00 00 A7 00 CD 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 

DEFROST in 0x09

    name	type	hex
    Fromd Kumo Str	message	FC 42 01 30 10 09 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 74 
    From Pump Str	message	FC 62 01 30 10 09 00 00 02 00 00 00 00 00 00 00 00 00 00 00 00 52 

???? in 0x09

    From Pump Str	message	FC 62 01 30 10 09 00 00 00 03 00 00 00 00 00 00 00 00 00 00 00 51

???? in 0x09

    From Pump Str	message	FC 62 01 30 10 09 00 00 00 04 00 00 00 00 00 00 00 00 00 00 00 50

--
1. `From Kumo = FC 41 01 30 10 07 01 00 AC 00 00 00 00 00 00 00 00 00 00 00 00 CA `
1. `From Pump = FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E `

--
1. `From Kumo = FC 41 01 30 10 01 0C 00 00 00 00 06 00 00 00 00 00 00 00 A8 00 C3 `
1. `From Pump = FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E `

--
1. `From Kumo = FC 41 01 30 10 01 04 00 00 00 00 00 00 00 00 00 00 00 00 AC 00 CD `
1. `From Pump = FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E `

--
1. `From Kumo = FC 41 01 30 10 01 04 00 00 00 00 00 00 00 00 00 00 00 00 A6 00 D3 `
1. `From Pump = FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E `

--
1. `From Kumo = FC 41 01 30 10 07 01 00 AD 00 00 00 00 00 00 00 00 00 00 00 00 C9` 
1. `From Pump = FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E` 

---

Trying to see what 0x04 is about..

    name	type	hex
    From Kumo Str	message	FC 42 01 30 10 02 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 7B 
    From Pump Str	message	FC 62 01 30 10 02 00 00 01 01 1C 00 00 00 00 83 A7 46 00 00 00 CD 
    From Kumo Str	message	FC 42 01 30 10 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 79 
    From Pump Str	message	FC 62 01 30 10 04 00 00 00 80 00 00 00 00 00 00 00 00 00 00 00 D9 
    From Kumo Str	message	FC 42 01 30 10 03 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 7A 
    From Pump Str	message	FC 62 01 30 10 03 00 00 0D 00 94 AE AE FE 42 00 09 E1 D9 00 00 5A 


---
I put the Thermal Off Fan in Extra Low in Heat


    name	type	hex
    From Kumo Str	message	FC 41 01 30 10 07 01 00 AD 00 00 00 00 00 00 00 00 00 00 00 00 C9 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 
    From Kumo Str	message	FC 41 01 30 10 1F 04 08 0C 10 14 18 3C 40 44 48 4C 50 54 58 00 BB 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 
    From Kumo Str	message	FC 41 01 30 10 21 1C 20 24 28 2C 30 34 38 5C 60 65 68 6C 70 00 A8 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 
    From Kumo Str	message	FC 42 01 30 10 20 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5D 
    From Pump Str	message	FC 62 01 30 10 20 04 08 0C 10 14 18 3C 40 44 48 4C 50 54 58 00 99 
    From Kumo Str	message	FC 42 01 30 10 22 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5B 
    From Pump Str	message	FC 62 01 30 10 22 1C 20 24 28 2C 30 34 38 5C 60 64 68 6C 70 00 87 
    From Kumo Str	message	FC 41 01 30 10 01 01 00 01 00 00 00 00 00 00 00 00 00 00 80 00 FB 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 
    From Kumo Str	message	FC 42 01 30 10 02 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 7B 
    From Pump Str	message	FC 62 01 30 10 02 00 00 01 01 0D 00 00 00 00 83 A4 46 00 00 00 DF 
    From Kumo Str	message	FC 42 01 30 10 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 79 
    From Pump Str	message	FC 62 01 30 10 04 00 00 00 80 00 00 00 00 00 00 00 00 00 00 00 D9 

---
I put the Thermal Off Fan in Selectable in Cool and Heat


    name	type	hex
    Fromd Kumo Str	message	FC 42 01 30 10 09 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 74 
    From Pump Str	message	FC 62 01 30 10 09 00 00 00 01 00 00 00 00 00 00 00 00 00 00 00 53 
    Fromd Kumo Str	message	FC 41 01 30 10 1F 04 08 0C 10 14 18 3C 40 44 48 4C 50 54 58 00 BB 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 
    Fromd Kumo Str	message	FC 41 01 30 10 21 1C 20 24 28 2C 30 34 38 5C 60 67 68 6D 70 00 A5 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 
    Fromd Kumo Str	message	FC 42 01 30 10 20 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5D 
    From Pump Str	message	FC 62 01 30 10 20 04 08 0C 10 14 18 3C 40 44 48 4C 50 54 58 00 99 
    Fromd Kumo Str	message	FC 42 01 30 10 22 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5B
    From Pump Str	message	FC 62 01 30 10 22 1C 20 24 28 2C 30 34 38 5C 60 64 68 6C 70 00 87
    Fromd Kumo Str	message	FC 41 01 30 10 01 01 00 01 00 00 00 00 00 00 00 00 00 00 80 00 FB 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 
    Fromd Kumo Str	message	FC 42 01 30 10 02 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 7B 
    From Pump Str	message	FC 62 01 30 10 02 00 00 01 01 0D 00 00 00 00 83 A4 46 00 00 00 DF 
 ---

Setting minimum cool value

    name	type	hex
    From Kumo Str	FC 41 01 30 10 07 01 00 AD 00 00 00 00 00 00 00 00 00 00 00 00 C9 
    From Pump Str	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 

---

Setting some value in position 1 (I dont know what that means!)

    name	type	hex
    Fromd Kumo Str	message	FC 42 01 30 10 09 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 74 
    From Pump Str	message	FC 62 01 30 10 09 00 00 00 01 00 00 00 00 00 00 00 00 00 00 00 53 
    Fromd Kumo Str	message	FC 41 01 30 10 1F 07 08 0C 10 14 18 3C 40 44 48 4C 50 54 58 00 B8 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 
    Fromd Kumo Str	message	FC 41 01 30 10 21 1C 20 24 28 2C 30 34 38 5C 60 64 68 6C 70 00 A9 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 
    Fromd Kumo Str	message	FC 42 01 30 10 20 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5D 
    From Pump Str	message	FC 62 01 30 10 20 04 08 0C 10 14 18 3C 40 44 48 4C 50 54 58 00 99 
    Fromd Kumo Str	message	FC 42 01 30 10 22 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5B 
    From Pump Str	message	FC 62 01 30 10 22 1C 20 24 28 2C 30 34 38 5C 60 64 68 6C 70 00 87 
    Fromd Kumo Str	message	FC 41 01 30 10 01 01 00 01 00 00 00 00 00 00 00 00 00 00 80 00 FB 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 

---

some settings

https://www.rfwel.com/downloads/MRCH1.pdf

to get them

    From Kumo FC 42 01 30 10 22 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5B
    From Pump FC 62 01 30 10 22 1C 20 24 28 2C 30 34 38 5C 60 64 68 6C 70 00 87 


this table is not right, it is a mess, as I figure this out from the strings

| message command | byte | example | function | info |
| ------------- | ------------- |  ------------- | ------------- | ------------- |
| 0x21 | 16 | 65 | ?? | Thermal Off Fan Operation (Heat Mode) 1=Extra Low |
| 0x21 | 16 | 66 |    | Thermal Off Fan Operation (Heat Mode) 2=Stop |
| 0x21 | 16 | 67 |    | Thermal Off Fan Operation (Heat Mode) 3=Selectable Fan Speed |
| 0x21 | 18 | 6B | ?? | Thermal Off Fan Operation (Cool Mode) 1=Extra Low |
| 0x21 | 18 | 6E |    | Thermal Off Fan Operation (Cool Mode) 2=Stop |
| 0x21 | 18 | 6D |    | Thermal Off Fan Operation (Cool Mode) 3=Selectable Fan Speed |

extra low in heat

    Fromd Kumo Str	message	FC 41 01 30 10 21 1C 20 24 28 2C 30 34 38 5C 60 65 68 6C 70 00 A8 

stop in heat

    Fromd Kumo Str	message	FC 41 01 30 10 21 1C 20 24 28 2C 30 34 38 5C 60 66 68 6C 70 00 A7 

stop in cool and heat

    From Pump Str	message	FC 41 01 30 10 21 1C 20 24 28 2C 30 34 38 5C 60 66 68 6E 70 00 A5

stop in cool

    From Pump Str	message	FC 41 01 30 10 21 1C 20 24 28 2C 30 34 38 5C 60 64 68 6E 70 00 A7

selectable in heat and cold

    Fromd Kumo Str	message	FC 41 01 30 10 21 1C 20 24 28 2C 30 34 38 5C 60 67 68 6D 70 00 A5 

low in heat, stop in cool

    From Pump Str	message	FC 41 01 30 10 21 1C 20 24 28 2C 30 34 38 5C 60 64 68 6C 70 00 A9

Auto Fan speed setting 2 - f5

    Fromd Kumo Str	message	FC 41 01 30 10 21 1C (22) 24 28 2C 30 34 38 5C 60 64 68 6C 70 00 A7  = fan (5) 2

Auto Fan speed setting 3 - f5

    Fromd Kumo Str	message	FC 41 01 30 10 21 1C (23) 24 28 2C 30 34 38 5C 60 64 68 6C 70 00 A6  = fan (5) 3

Auto Fan speed setting 1 - f5

    Fromd Kumo Str	message	FC 41 01 30 10 21 1C (21) 24 28 2C 30 34 38 5C 60 64 68 6C 70 00 A8

***

This somehow marks the prohibits to disable change in power (I have a sneaking suspicious this is managed by the adapter, not the unit)

    name	type	hex
    Fromd Kumo Str	message	FC 42 01 30 10 02 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 7B 
    From Pump Str	message	FC 62 01 30 10 02 00 00 01 01 15 06 03 00 00 83 B5 46 00 00 00 BD 

    Fromd Kumo Str	message	FC 42 01 30 10 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 79 
    From Pump Str	message	FC 62 01 30 10 04 00 00 00 80 00 00 00 00 00 00 00 00 00 00 00 D9 

    Fromd Kumo Str	message	FC 42 01 30 10 03 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 7A 
    From Pump Str	message	FC 62 01 30 10 03 00 00 0E 00 88 B0 B0 FE 42 00 09 E4 8C 00 00 AB 

    Fromd Kumo Str	message	FC 42 01 30 10 09 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 74 
    From Pump Str	message	FC 62 01 30 10 09 00 00 00 05 00 00 00 00 00 00 00 00 00 00 00 4F 

    Fromd Kumo Str	message	FC 42 01 30 10 02 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 7B 
    From Pump Str	message	FC 62 01 30 10 02 00 00 01 01 15 06 03 00 00 83 B5 46 00 00 00 BD 

    Fromd Kumo Str	message	FC 42 01 30 10 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 79 
    From Pump Str	message	FC 62 01 30 10 04 00 00 00 80 00 00 00 00 00 00 00 00 00 00 00 D9 

    Fromd Kumo Str	message	FC 42 01 30 10 03 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 7A 
    From Pump Str	message	FC 62 01 30 10 03 00 00 0E 00 88 B0 B0 FE 42 00 09 E4 8C 00 00 AB 

    Fromd Kumo Str	message	FC 42 01 30 10 09 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 74 
    From Pump Str	message	FC 62 01 30 10 09 00 00 00 05 00 00 00 00 00 00 00 00 00 00 00 4F 

    Fromd Kumo Str	message	FC 42 01 30 10 02 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 7B 
    From Pump Str	message	FC 62 01 30 10 02 00 00 01 01 15 06 03 00 00 83 B5 46 00 00 00 BD 

    Fromd Kumo Str	message	FC 42 01 30 10 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 79 
    From Pump Str	message	FC 62 01 30 10 04 00 00 00 80 00 00 00 00 00 00 00 00 00 00 00 D9 

    Fromd Kumo Str	message	FC 42 01 30 10 03 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 7A 
    From Pump Str	message	FC 62 01 30 10 03 00 00 0E 00 88 B0 B0 FE 42 00 09 E4 8C 00 00 AB 

    Fromd Kumo Str	message	FC 42 01 30 10 09 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 74 
    From Pump Str	message	FC 62 01 30 10 09 00 00 00 05 00 00 00 00 00 00 00 00 00 00 00 4F 

    Fromd Kumo Str	message	FC 41 01 30 10 07 01 00 B0 00 00 00 00 00 00 00 00 00 00 00 00 C6 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 
 
***

I think this is changing if dry mode works or not (toggle?)

    name	type	hex
    From Kumo Str	message	FC 41 01 30 10 07 01 00 B2 00 00 00 00 00 00 00 00 00 00 00 00 C4 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 



