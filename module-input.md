Part of analog input schematics like op-amp is actually on [module-mcu](module-mcu) which accepts 0-5v analog signals.



Most common most consistent analog inputs:
* CLT
* IAT
* VBatt
* First Primary TPS
* First Pedal Position Sensor

Simplest to use analog inputs above the most standard 
* map2
* map3
* o2s2 
* aux

Res1 Res2 Res3 Sens1 Sens2 Sens3 Sens4 are currently only used for digital inputs and switches.

See implementation notes at https://github.com/rusefi/hellen154hyundai/issues/19