When you have decided to create a Dice Tower and use my designed PCB for it I have a soldering guide for you. I made it as complete as possible. It's a long document but it's very scrollable. Most images in this document are clickable to see the original sized image.

Have some suggestions, improvements or other remarks? Please file an issue for it and if approved I can change this document.

## Materials

These are most of the materials you will need:

[![Most of the needed materials](img/PCB-soldering-guide/tna_lot_of_parts_numbered.jpg)](img/PCB-soldering-guide/a_lot_of_parts_numbered.jpg)

| Number | Amount | Material                          | Purpose                                                     |
| :----: | :----: | :-------------------------------- | :---------------------------------------------------------- |
|    1   |   31   | 100 Ω resistor                    | Drive all cold white leds in the tower and 4 lanterns.      |
|    2   |    1   | 4.7 kΩ resistor                   | To create an external pull-up for the configuration button. |
|    3   |   20   | 5 mm cold white led               | To let the tower shine in a beatiful way.                   |
|    4   |    3   | 5 mm red led                      | Eyes of the skull on the tower & continous power led.       |
|    5   |    3   | 5 mm yellow led                   | Campfire                                                    |
|    6   |    1   | Wemos D1 mini / Wemos D1 mini pro | The heart of the machine. Model doesn't bother much but we mainly release for the Wemos D1 mini. For the Wemos D1 mini pro you'll need to re-compile the sketch in Arduino. |
|    7   |    1   | Angled tactile momentairy button 6x6x5mm | Configuration button                                 |
|    8   |    1   | 5 mm green led                    | Configuration / status led                                  |
|    9   |    1   | SW-18010P vibration sensor or other dice detection system | We use the SW-18010P as dice detector but anything which can set Wemos D1 mini's pin D3 to HIGH is possible. |
|   10   | 6 - 14 | Male header pin                   | To populate the connections for `Trigger` and `Power output`. If desired also for `P1`. |
|   11   | 1 - 2  | Wrapping wire (any color or black and red) | One roll of wrapping wire can be enough but to distinguish negative and positive connections of the leds from each other it is advisable to use black and red wrapping wires. |
|   12   |    1   | Solder                            | Ofcourse. How else would you solder all parts to the PCB?   |

And not on the picture:

| Number | Amount | Material                          | Purpose                                                     |
| :----: | :----: | :-------------------------------- | :---------------------------------------------------------- |
|   13   |    1   | Shrinking tube 2 mm               | To protect any open conductive material against short circuits.   |
|   14   |    1   | PCB                               | And ofcourse my own designed PCB.                           |

## Tools

### Stripping plier

[![Stripping plier](img/PCB-soldering-guide/tnstripping_plier.jpg)](img/PCB-soldering-guide/stripping_plier.jpg)

To strip the end of the wires it's best to use a stripping plier. As an alternative you can use a lighter and remove the molten part with you index finger and thumb.

### Soldering iron

[![Soldering iron](img/PCB-soldering-guide/tnsoldering_iron.jpg)](img/PCB-soldering-guide/soldering_iron.jpg)

To solder all materials onto the PCB you'll need ofcourse a soldering iron! I personally use an USB soldering iron. The wire is not too stiff and you can easily plug it in any USB charger which at least delivers 1,5A. But generally a normal soldering iron with a bit more heat or even heat control would be better to melt the solder a bit more easily.

### Side cutter

[![Soldering iron](img/PCB-soldering-guide/tnside_cutters.jpg)](img/PCB-soldering-guide/side_cutters.jpg)

To cut all overflow legs you'll need a side cutter. I prefer the yellow one on the image above. That one is more flat and stronger to cut through the legs easily and as flat as you almost can't see a leg anymore at the other side of the PCB than you soldered the material on. I don't know whether that side cutter has any special name because I couldn't find it anymore in my order history.

### Helping / third hand

[![Helping hand](img/PCB-soldering-guide/tnhelping_hand.jpg)](img/PCB-soldering-guide/helping_hand.jpg)

Sometimes you need to solder things with one hand, hold the pCB with the other hand and you actually need another hand to hold a material in place. An helping / third hand can be the solution for this issue. It is very advisable to have one.

## Work in progress...

More text has yet to come...