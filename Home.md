# What is Hellen One?

Hellen One is a DIY PnP ECU board construction toolset.

Do you have a car with a rare or non-standard ECU connector pinout?

Do you want a custom DIY ECU but don't want to design it from scratch?

Hellen One Platform is a new take on a modular approach to rusEFI ECU - both universal and plug-and-play.
A number of functional building modules is developed with the intention of easily combining those depending on the specific PCB use case, by simply interconnecting them by merging a number of reusable modules on a single PCB.

The idea behind Hellen One is that anyone can do a "frame" board with just module footprints in ANY software, and then use an automated script to merge the frame with the modules together and get a ready-to-fab board!

## What is a frame?

Hellen One frame is a 'skeleton' PCB project, which treats the modules as 'empty' footprints with pads and connects them all together.

One would use For example KiCad to design frame PCB and generate gerbers, BOM and PDF. Those gerbers+PDF would be consumed by Hellen One merge script to produce overall gerbers, BOM and PDF.

![x](images/hellen-one-frame-example.png)

## What is a module?

Think of the modules as "non integrated circuits", similar to how ASIC is a footprint.

There is no need to know what is in the module, just need to know what the inputs/outputs are.

Hellen One module is never intended to be separate PCBs, they are like building blocks inside a 'frame' board. Modules are published as footprints (used in a frame) with gerbers (contains the 'insides' of a module).

<board_example_img.png>

## What is a board?

The ready-to-fab board files are created automatically by Hellen One scripts, using the frame and module files, by merging them in one PCB.

# [List of Hellen One boards](boards):

* [Hellen121vag](https://github.com/rusefi/rusefi/wiki/Hellen121VAG) An open-source 121-pin sample board, partially compatible with VAG ME7.x connectors.

* https://github.com/rusefi/hellen154hyundai Genesis Coupe

* https://github.com/rusefi/alphax-2chan smaller Hellen universal unit

* https://github.com/rusefi/alphax-4chan universal board for 4 cylinder applications

* [Hellen81](Hellen81)

  An ultracompact and cheap yet full-functional 8-Cylinder ECU board compatible with M7.9.7/ME7.9.7/ME7.8.8/Yanvar7.2/Micas10.3.

* A number of commercial PnP projects based on Hellen One Platform:
  * [Hellen72](https://rusefi.com/s/hellen72), a PnP rusEFI ECU for Mazda Miata NB2
  * Hellen128mercedes
  * Hellen55bmw
  * Hellen64_miata99
  * Hellen88bmw
  * Hellen134bmw

# [List of Hellen One modules](modules):
  * [MCU](module-mcu) module, the "brain" of ECU, which controls other modules (74 I/Os, USB, SWD, 2xSPI, I2C, CAN, UART);
  * [input](module-input) module, takes care of all analog and digital signals from sensors (24 inputs total);
  * [sd](module-sd) module, a micro-SD card adapter for rusEFI datalogger;
  * [ign8](module-ign8) module, has 8 low-voltage drivers for logic-level ignition Coil-On-Plugs or igniters;
  * [Mega-MCU](module-mega-mcu) all of the above integrated together;
  * [output](module-output) module, has power drivers for injectors, actuators, relays and other peripherals, 28 outputs total;
  * [module-power12-and-5](module-power12-and-5) module, handles battery and ignition switch voltages and is a power source for low-voltage ECU circuitry;
  * [knock](module-knock) module, knock sensor signal pre-processor;
  * [can](module-can) module, a CAN interface transceiver;
  * [lin](module-lin) module, a LIN (K-Line) interface transceiver;
  * [stlink](module-stlink) module, a ST-Link/V2mini connector for debugging;
  * [vr-discrete](module-vr-discrete) rusEFI VR decoder;
  * [vr](module-vr) MAX9926 Variable Reluctance signal conditioner;
  * [wbo](module-wbo) Wideband Oxygen Sensor controller;
  * [power12](module-power12) module, handles battery and ignition switch voltages;
  * [power5](module-power5) module, is a power source for low-voltage ECU circuitry;

# [How to create a new board?](board-howto)

First thing first, please check if a similar [Hellen One board](boards) already exists. Maybe you can adapt the existing design for your needs. Most of the boards are extremely flexible with lots of extended features.

If you want to create a Hellen One board from scratch, here's a rough plan:
* create a pinout spreadsheet for your ECU connector, with detailed pin descriptions; for example https://docs.google.com/spreadsheets/d/1H0cZPAJFbpprgSu1Y8BiAYzXbqddvIn-Hhod4QCVQwk/edit
* create an accurate drawing of a board that fits inside your ECU case;
* use your favorite EDA software (Kicad, Altium CircuitMaker/Designer) and create a new project for your ECU frame;
* add [modules](modules) from Hellen One library to your schematics;
* create a component and footprint of your ECU connector and add it to your project;
* connect all the modules and connector using the pinout spreadsheet;
* add some LEDs, USB connectors, labels etc., and finish the pcb design of your frame;
* export your frame into a separate folder: gerbers, schematics, BOM, CPL;
* run Hellen One script to merge your frame with the modules and get a ready-to-fab board files!

[More info...](board-howto)

# [How to create a new module?](module-howto)

[More info...](module-howto)

# [How to use the scripts to create a board?](scripts-howto)

[More info...](module-howto)
