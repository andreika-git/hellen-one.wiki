mega mcu is part of the second generation of hellen ECU modules. mega mcu consists of what what previously done separately:
* mcu
* input module
* ignition module with LEDs
* CAN transceiver
* reset & PROG/DFU buttons
* SD card
* 3.3 reference voltage for WBO modules (WBO modules NOT part of mega)
* baro & accelerometer sensors

# Power Management

OUT_PWR_EN with pulldown. Logic high enables:
* V33_SWITCHABLE;
* V5A_SWITCHABLE;
* uSD card;
* input submodule: OpAmps, multiplexer, pullups;
* TLS115 protected 5V output if connected to power 12 and 5 module.

[schematics 0.2](https://github.com/andreika-git/hellen-one/blob/master/modules/mega-mcu144/0.2/mega-mcu144-schematic.PDF)

[schematics 0.1](https://github.com/andreika-git/hellen-one/blob/master/modules/mega-mcu144/0.1/mega-mcu144-schematic.PDF)

## Changelog

# 0.7
BOOT1, LED IO on module edge

[Too big SD capacitance fix](https://github.com/andreika-git/hellen-one/issues/353)

# 0.5
[CAN wake-up fix](https://github.com/andreika-git/hellen-one/commit/92bfd36fcd251dc53f9ab6b956f9e33ff948c83b)

# 0.4
[analog inputs bug FIXED](https://github.com/andreika-git/hellen-one/issues/290)

# 0.3
power supply: sleep mode fixes

[analog inputs bug ADDED](https://github.com/andreika-git/hellen-one/issues/290)

# 0.2
[Power supply architecture update](https://github.com/andreika-git/hellen-one/issues/139)

# 0.1 
It's alive and it's compact!