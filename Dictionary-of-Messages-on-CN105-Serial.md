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
| 0x20  |  |
| 0x21  |  |
| 0x22  |  |
| 0x1F  |  |

New Info (I think)
--

    name	type	hex
    Fromd Kumo Str	message	FC 41 01 30 10 01 07 00 01 01 00 00 00 00 00 00 00 00 00 A7 00 CD 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 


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


| message command | byte | example | function | info |
| ------------- | ------------- |  ------------- | ------------- | ------------- |
| 0x21 | 16 | 65 | ?? | Thermal Off Fan Operation (Heat Mode) 1=Extra Low |
| 0x21 | 16 | 66 |    | Thermal Off Fan Operation (Heat Mode) 2=Stop |
| 0x21 | 16 | 67 |    | Thermal Off Fan Operation (Heat Mode) 3=Selectable Fan Speed |


extra low in heat

    name	type	hex
    Fromd Kumo Str	message	FC 41 01 30 10 1F 04 08 0C 10 14 18 3C 40 44 48 4C 50 54 58 00 BB 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 
    Fromd Kumo Str	message	FC 41 01 30 10 21 1C 20 24 28 2C 30 34 38 5C 60 65 68 6C 70 00 A8 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 
    Fromd Kumo Str	message	FC 42 01 30 10 20 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5D 
    From Pump Str	message	FC 62 01 30 10 20 04 08 0C 10 14 18 3C 40 44 48 4C 50 54 58 00 99 
    Fromd Kumo Str	message	FC 42 01 30 10 22 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5B 
    From Pump Str	message	FC 62 01 30 10 22 1C 20 24 28 2C 30 34 38 5C 60 64 68 6C 70 00 87 
    Fromd Kumo Str	message	FC 41 01 30 10 01 01 00 01 00 00 00 00 00 00 00 00 00 00 80 00 FB 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 

stop in heat

    name	type	hex
    Fromd Kumo Str	message	FC 41 01 30 10 1F 04 08 0C 10 14 18 3C 40 44 48 4C 50 54 58 00 BB 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 
    Fromd Kumo Str	message	FC 41 01 30 10 21 1C 20 24 28 2C 30 34 38 5C 60 66 68 6C 70 00 A7 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 
    Fromd Kumo Str	message	FC 42 01 30 10 20 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5D 
    From Pump Str	message	FC 62 01 30 10 20 04 08 0C 10 14 18 3C 40 44 48 4C 50 54 58 00 99 
    Fromd Kumo Str	message	FC 42 01 30 10 22 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5B 
    From Pump Str	message	FC 62 01 30 10 22 1C 20 24 28 2C 30 34 38 5C 60 64 68 6C 70 00 87 
    Fromd Kumo Str	message	FC 41 01 30 10 01 01 00 01 00 00 00 00 00 00 00 00 00 00 80 00 FB 
    From Pump Str	message	FC 61 01 30 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 5E 

selectable in heat and cold

    name	type	hex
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

