![Work in Progress. This Wiki is not finished yet and thus may contain incomplete or incorrect information. Once finished this message will be removed.](img/wiki_work_in_progress.png)

## Navigation

| Previous page                      |                          Next page |
| :--------------------------------- | ---------------------------------: |
| [PCB soldering guide](PCB-soldering-guide) |                     [Tools](Tools) |

## Introduction

This page describes which components you will need per PCB of the Dice Tower project.

## Main PCB

Below are the components needed to solder the main PCB designed by me:

| Amount | Component                         | Purpose                                                     |
| :----: | :-------------------------------- | :---------------------------------------------------------- |
|   31   | 100 Ω resistor                    | Drive all cold white leds in the tower and 4 lanterns.      |
|    1   | 4.7 kΩ resistor                   | To create an external pull-up for the configuration button. |
|   20   | 5 mm cold white led               | To let the tower shine in a beatiful way.                   |
|    3   | 5 mm red led                      | Eyes of the skull on the tower & continous power led.       |
|    3   | 5 mm yellow led                   | Campfire                                                    |
|    1   | Wemos D1 mini (basic functionality) / Wemos D1 mini pro (basic functionality) / MH-ET LIVE ESP32 MiniKit (extended functionality) | The heart of the machine. Model doesn't bother much but we mainly release for the MH-ET LIVE ESP32 MiniKit and Wemos D1 mini. With the MH-ET LIVE ESP32 MiniKit you have extended functionality like the ability to attach a display module with animations, adjusting settings and (a) virtual dice(s). |
|    2   | Angled tactile momentairy button 6x6x5mm | Configuration button and reset button.                        |
|    1   | 5 mm green led                    | Configuration / status led                                  |
|    1   | SW-18010P vibration sensor or other dice detection system | We use the SW-18010P as dice detector but anything which can set Wemos D1 mini's pin `D3`or MH-ET LIVE ESP32 MiniKit's `IO17` to `HIGH` is possible. |
| 1 - 2  | Male header pin: 2x3 double row or 2 single rows 1x3 | To populate the connections for `TRIGGER / DATA IN` and `Power output`. If desired you can populate the whole rows on the left side of the PCB. In that case you'll need double row 2 x 32 or 2 single rows 1 x 32. |
|    2   | Double row 2 x 10 female header   | To be able to attach the MH-ET LIVE ESP32 MiniKit to the PCB. If you decide to use the Wemos D1 Mini (pro) you can use 2 single row 1 x 8 female headers from `TX` to `5V` and `RST` to `3V3`. |
|    2   | Double row 2 x 10 male header     | To be able to attach the MH-ET LIVE ESP32 MiniKit to the PCB. If you decide to use the Wemos D1 Mini (pro) you can use 2 single row 1 x 8 male headers from `TX` to `5V` and `RST` to `3V3`.
| 1 - 2  | Wrapping wire (any color or black and red) | One roll of wrapping wire can be enough but to distinguish negative and positive connections of the leds from each other it is advisable to use black and red wrapping wires. |
|    1   | Solder                            | Ofcourse. How else would you solder all parts to the PCB?   |
|    1   | Shrinking tube 2 mm               | To protect any open conductive material against short circuits.   |
|    1   | PCB                               | And ofcourse my own designed main PCB.                           |

Optional:

| Amount | Component                         | Purpose                                                     |
| :----: | :-------------------------------- | :---------------------------------------------------------- |
|    1   | DB9 serial connector              | To be able to connect the main PCB with the display module. Only applicable if you use the MH-ET LIVE ESP32 MiniKit. |
|    1   | SMD 0805 blue led                 | For the SMD led spot called `SL1`. Currently it isn't in use for anything special. |
|    1   | SMD 0805 red led                  | For the SMD led spot called `SL2`. Currently it isn't in use for anything special. |
|    1   | SMD 1206 22 Ω resistor            | For the SMD resistor spot called `SR1` to drive the blue SMD led. |
|    1   | SMD 1206 100 Ω resistor           | For the SMD resistor spot called `SR2` to drive the red SMD led. |

## Display module PCB

The main PCB already has some room for customization but the display module has even more room for customization.

For a simple to solder project I would recommend this components list.

| Amount | Component                         | Purpose                                                     |
| :----: | :-------------------------------- | :---------------------------------------------------------- |
|    1   | 22 Ω resistor                     | For the blue display indicator led.                         |
|    1   | 150 Ω resistor                    | For the red power led.                                      |
|    2   | 4.7 kΩ resistor                   | External pull-up for the up and down buttons.               |
|    1   | 5 mm blue led                     | Display indicator led                                       |
|    1   | 5 mm red led                      | Power led                                                   |
|    2   | Angled tactile momentary button 6x6x5mm | Up and down buttons                                        |
|    1   | Regular tactile momentary button 6x6x5 | Select button                                              |
|    1   | DB9 serial connector              | To be able to connect the display module to the main PCB.  |
| 1 - 2  | Wrapping wire (any color or black and red) | One roll of wrapping wire can be enough but to distinguish negative and positive connections of the leds from each other it is advisable to use black and red wrapping wires. You can use the same wrapping wire as you use for the main PCB.|
|    1   | Solder                            | Ofcourse. How else would you solder all parts to the PCB? You can use the same solder wire as you use for the main PCB. |
|    1   | Shrinking tube 2 mm               | To protect any open conductive material of seperate (luminated) buttons and leds against short circuits. You can use the same shrinking tube as for the main PCB. |
|    1   | PCB                               | And ofcourse my own designed main PCB.                           |

Some suggestion to use the display module PCB in other ways:
* Not using the display indicator led `IND_LED`. In that way you also don't need to solder a 22 Ω resistor on `R3`.
* Using a luminated button. In that case you still have to solder a resistor on `R3`. The led it self an be connected to `IND_LED +` and `IND_LED -` on the bottom of the PCB. The best is to use the luminated button as select button. In that case you also can leave the 6x6x5 mm `BTN_SEL` unpopulated and instead solder the button part of the luminated button to `BTN_SEL +` and `BTN_SEL -` on the bottom of the PCB.
* Not using power led `PWR_LED`. In that case also don't need to solder a resistor on `R4`.