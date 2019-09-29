Ofcourse you can build your own prototype on a prototype board but if you want to take the PCB a step further you can choose to use a well designed PCB especially for the Dice Tower.

I created a PCB design on [EasyEDA](https://www.easyeda.com): <https://easyeda.com/Joennuh/Dice-Tower> From EasyEDA you can easily export the Gerber files directly to PCB manufacturer [JLCPCB](https://www.jlcpcb.com) without the need of downloading and uploading the Gerber files. At JLCPCB you can order 5 copies of the PCB for only $2,=. That is quite neat. EasyEDA nor JLCPCB don't sponsor me and the links to them aren't affiliate links. I'm just an enthousiast about these websites.

The name "The BIG Site" on the PCB design is a kind of pseudonym and [website](https://www.thebigsite.nl "Website in Dutch!") I use for working on websites and electronics.

## Design
### Front
![Front side of the PCB](img/PCB/PCB_v1_rev002_front.jpg)

### Back
![Back side of the PCB](img/PCB/PCB_v1_rev002_back.jpg)

## Materials to match with the PCB
### Development board
The PCB uses the Wemos D1 mini as development board to drive the interactive leds and buttons. Currently the project doesn't use the WiFi capability of the Wemos D1 mini but the advantage of the choice to use this board is that WiFi functions can be added later on easily.

### Leds and resistors
As long that you do not exceed the following limits you can use any led:
- Maxmimum 3.3V, 12 mA for the leds driven by the Wemos D1 mini (eyes, campfire and configuration/status led).
- Maxmimum 3.3V for the power led (not driven by GPIO but still the 3.3V power of the Wemos D1 mini).
- Maxmimum 5V for any other led.

As far as we found the data for it we do use the leds and resistors in the table below. We also specify to which power line it will be connected.
You might need to recalculate resistor values if you use other leds with other characteristics.
On our prototype PCB we did use SMD leds with other characteristics and thus also other resistors. Please see our [Prototype PCB page](Prototype-PCB) for more information.

| Amount | Color          | Working voltage | Working current | Function                          | Power | Resistor |
| -----: | :------------- | :-------------- | :-------------- | :-------------------------------- | :---- | :------- |
| 3      | red            | 1.9 - 2.1 V     | 20 mA           | Eyes & power led                  | 3.3V  | 100 Ω    |
| 3      | yellow         | 1.9 - 2.1 V     | 20 mA           | Campfire                          | 3.3V  | 100 Ω    |
| 1      | green          | 1.9 - 2.1 V     | 20 mA           | Configuration / status led        | 3.3V  | 100 Ω    |
| 20     | cold white     | 3.0 - 3.2 V     | 20 mA           | Lights in the tower               | 5V    | 100 Ω    |
| 4      | warm white (1) | 3.1 V (1)       | 20 mA (1)       | Lanterns around collection bin    | 5V    | 100 Ω    |
| 1      | -              | -               | -               | Resistor for configuration button | 3.3V  | 4.7 kΩ   |

(1): The seller of the miniature lanterns did not specify the exact color, working voltage and working current. The seller only specified that it should operate on 3 to 5 volts. I assume it will be a warm white led with a working voltage of 3.1 and a working current of 20 mA.

The placement of the leds and resistors is as follows:

| PCB Object name | Material        | Remarks                                                                                                         |
| :-------------- | :-------------- | :-------------------------------------------------------------------------------------------------------------- |
| L1 - L20        | Cold white leds | Connect with long (wrapping) wires to the leds in the tower it self.                                            |
| L21 - L24       | Lanterns        | Connect with long (wrapping) wires to the lanterns around the collection bin.                                   |
| EYE1, EYE2      | Red leds        | Connect with long (wrapping) wires to the red leds behind the eyes of the skull on the tower.                   |
| FIRE1 - FIRE3   | Yellow leds     | Connect with long (wrapping) wires to the yellow leds at the campfire.                                          |
| PWR             | Red led         | On the right side of the PCB. Advisable to bend the leads to let the led shine to the right instead of the top. |
| CFG             | Green led       | On the right side of the PCB. Advisable to bend the leads to let the led shine to the right instead of the top. |
| R1 - R31        | 100 Ω resistors | Don't forget the diagonal R24 in the upper left corner and R30 and R31 in the top right corner!                 |
| R32             | 4.7 kΩ resistor | Near the configuration button.                                                                                  |

### Configuration button
Any button could do (just connect it a wire to the PCB) but for the PCB I have chosen for a sidewards 6 x 6 mm tactile button. Any depth of the button could do but I use the default one of 5 mm.

### Trigger
The trigger provides a signal to the D3 pin of the Wemos D1 mini when a dice rolling through the tube of the Dice Tower has been detected. The trigger can be a anything that shorts the D3 pin of the Wemos D1 mini to ground. This could be for example 2 pieces of aluminium hitting each other when a dice rolls on it.

We have chosen for the SW-18010P vibration sensor of which `DO` connects to `+ / Data in` on the PCB, `GND` to one of the `GND` pins on the top right area of the PCB and `VCC` to the `3V3` `+` pin in the `Power` section of the PCB.

When you use a button or any other electrical object that can short a circuit you can just use the 2 pins in the `Trigger` area of the PCB`. Polarity doesn't matter in that case.

### Pin headers
You could decide to propogate the leds connections with pin headers so you can easily attach and detach led wires to it. Welding wires directly to the leds connections is something I would recommend to save some space in your enclosure.