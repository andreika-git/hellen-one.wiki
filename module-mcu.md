
See also notes at https://github.com/rusefi/rusefi/blob/master/firmware/config/boards/hellen/hellen_meta.h


[mcu 176 0.1](https://github.com/andreika-git/hellen-one/blob/master/modules/mcu/0.1/mcu-schematic.pdf)


[TC2030 on-board](https://github.com/rusefi/rusefi/wiki/Tag-Connect-TC2030)

# Supply Input
5v

# Supply Output
5v for analog sensors based on LC-filtered 5v input. This way we isolate op-amp power supply from sensor and etc noises.

&#128721; NOT protected against grounding

&#128721; NOT protected against +12 back-feed


Random note:
mcu 144 v0.5 has approximately 6 totally unused/not connected stm32 GPIO pins (this has changed with rev 0.7)

mcu 176 v0.5 has approximately 16 totally unused/not connected stm32 GPIO pins


See also [module-input](module-input) for analog inputs info

FAQ:

Q: why do we have op-amps?

A: TBD

# Changelog

rev 0.7:

* A few more pins are exposed

rev 0.6:

* Improved 5v sensor output protection see https://github.com/andreika-git/hellen-one/blob/master/CHANGELOG.md#mcu-06-and-mcu144-06
