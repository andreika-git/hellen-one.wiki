* 8 x high current low side outputs (injector IAT VVT etc)
* 🔴 Not recommended for new designs due to [NO CURRENT LIMITATION ON WEAK OUTPUTS uln2003](https://github.com/andreika-git/hellen-one/issues/360) 🔴
* at the moment there is no replacement see https://github.com/rusefi/uaefi/ https://github.com/rusefi/alphax-4chan https://github.com/rusefi/hellen154hyundai


At the moment we have two small H-bridges. At the moment we have some estimates for limitations:

![Output list](images/module-output-table.png)

[Schematics 0.2](https://github.com/andreika-git/hellen-one/blob/master/modules/output/0.2/output-schematic.pdf)

See also [Dumb-Coils-Igniters](Dumb-Coils-Igniters)

# Parts Options

Vds >= 40V, Rds < 0.2, current 1.5А+, switch time

* AUIPS2041LTR

* ZXMS6005SGTA (source tab pad) or ZXMS6005DGTA (drain tab pad)

* BSP76E6433HUMA1


The module uses SOT-223 footprints with an isolated tab pad:

![Isolated tab-pad for power transistors](images/module-output-sot223-isolated-tab-pad.png)

So it can be either source or drain pad pinout:

![Source tab-pad supported](https://user-images.githubusercontent.com/48498823/224889246-04b6582b-fb87-4eee-b2cb-5375b57772f3.png) ![Drain tab-pad supported](https://user-images.githubusercontent.com/48498823/224889261-eb203859-0475-4970-89bc-cc7a8bf4ce8b.png)



Not an option BSP75GTA
BTS3205N (too weak) VNN1NV04 (did not work on real vehicle for unknown reasons)