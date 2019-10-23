![Work in Progress. This Wiki is not finished yet and thus may contain incomplete or incorrect information. Once finished this message will be removed.](img/wiki_work_in_progress.png)

## Navigation

| Previous page                      |                          Next page |
| :--------------------------------- | ---------------------------------: |
|                                    |        [Components](Components.md) |

When you have decided to create a Dice Tower and use my designed PCB for it I have a soldering guide for you. I made it as complete as possible. It is based on my own soldering experience and I'm not an expert. So I wont claim this is the best soldering guide available but I'm hopefull that it will be a good start for some people. It's a long document but it's very scrollable. Most images in this document are clickable to see the original sized image.

Have some suggestions, improvements or other remarks? Please file an issue for it and if approved I can change this document.

## Components

These are most of the components you will need:

[![Most of the needed components](img/PCB-soldering-guide/tna_lot_of_parts_numbered.jpg)](img/PCB-soldering-guide/a_lot_of_parts_numbered.jpg)

| Number | Amount | Component                         | Purpose                                                     |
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

| Number | Amount | Component                         | Purpose                                                     |
| :----: | :----: | :-------------------------------- | :---------------------------------------------------------- |
|   13   |    1   | Shrinking tube 2 mm               | To protect any open conductive material against short circuits.   |
|   14   |    1   | PCB                               | And ofcourse my own designed PCB.                           |

## Tools

### Stripping plier

[![Stripping plier](img/PCB-soldering-guide/tnstripping_plier.jpg)](img/PCB-soldering-guide/stripping_plier.jpg)

To strip the end of the wires it's best to use a stripping plier. As an alternative you can use a lighter and remove the molten part with you index finger and thumb.

### Soldering iron

[![Soldering iron](img/PCB-soldering-guide/tnsoldering_iron.jpg)](img/PCB-soldering-guide/soldering_iron.jpg)

To solder all components onto the PCB you'll need ofcourse a soldering iron! I personally use an USB soldering iron. The wire is not too stiff and you can easily plug it in any USB charger which at least delivers 1,5A. But generally a normal soldering iron with a bit more heat or even heat control would be better to melt the solder a bit more easily.

### Side cutter

[![Soldering iron](img/PCB-soldering-guide/tnside_cutters.jpg)](img/PCB-soldering-guide/side_cutters.jpg)

To cut all overflow legs you'll need a side cutter. I prefer the yellow one on the image above. That one is more flat and stronger to cut through the legs easily and as flat as you almost can't see a leg anymore at the other side of the PCB than you soldered the component on. I don't know whether that side cutter has any special name because I couldn't find it anymore in my order history.

### Helping / third hand

[![Helping hand](img/PCB-soldering-guide/tnhelping_hand.jpg)](img/PCB-soldering-guide/helping_hand.jpg)

Sometimes you need to solder things with one hand, hold the PCB with the other hand and you actually need another hand to hold a component in place. An helping / third hand can be the solution for this issue. It is very advisable to have one.

## Soldering

This is a general soldering guide. The photos are taken with a PCB of another project of mine but the instructions are very general.

### Preparation

First off all you'll need to let your soldering iron heat up. Most soldering irons will do this pretty fast but some may need some time.

### Start with the little things

It is best to start with low components and then continue with components that are a bit higher than that. And so on. I would say: start with the resistors since they are pretty flat and there are many of them. Then you can continue with female pin headers, then the onboard leds, followed by the button, female pin headers and finally the wires.

### Resistors

On the PCB you find 32 places to put resistors on. They are labeled `R1` to `R32`. From `R1` to `R31` is meant for the 31 100 Ω resistors. Don't forget `R24` in the upper left corner and `R30` and `R31` in the upper right corner!`R32` is meant for the 4.7 kΩ resistor near the button.

| ![100 Ω resistor](img/PCB-soldering-guide/resistor_100_ohm.jpg) | ![4.7 kΩ resistor](img/PCB-soldering-guide/resistor_4.7_kilo-ohm.jpg) |
| --------------------------------------------------------------- | --------------------------------------------------------------------- |
| 100 Ω resistor                                                  | 4.7 kΩ resistor                                                       |

Resistors do have colored bands on them. This does tell you the value of the resistor. To calculate resistor values there are plenty of websites and apps to help you out. An website you can visit to get some explanation about the color bands on resistors is <http://www.resistorguide.com/resistor-color-code/>. My favorite Android app to help me calculate resistor values is [ElectroDroid](https://play.google.com/store/apps/details?id=it.android.demi.elettronica). You can also measure the resistor value with the Ohm measurement function of a multimeter ofcourse.

[![Resistor with bend legs](img/PCB-soldering-guide/tnresistor_bend_legs.jpg)](img/PCB-soldering-guide/resistor_bend_legs.jpg)

To put the resistor on the PCB bend the legs of the resistor in angle of about 90 degrees close to the body of the resistor.

[![Resistor placed on the PCB](img/PCB-soldering-guide/tnresistor_placed_on_PCB.jpg)](img/PCB-soldering-guide/resistor_placed_on_PCB.jpg)

Then place the resistor with bend legs in the holes at both sides of the retangle with `R...` in it where the `...` stands for a number. It doesn't matter which leg goes in which of the 2 holes. Polarity doesn't matter with resistors.

[![Resistor placed on the PCB](img/PCB-soldering-guide/tnresistor_on_PCB_bend_legs.jpg)](img/PCB-soldering-guide/resistor_on_PCB_bend_legs.jpg)

Then turn over the PCB and while holding the resistor against the PCB bend the legs of the resistor with your other hand. The bent legs hold the resistor in place.

[![Warm up solder pad](img/PCB-soldering-guide/tnwarm_up_solder_pad.jpg)](img/PCB-soldering-guide/warm_up_solder_pad.jpg)

Now put the tip of your solder iron against the solder pad (the shiny round thing where the leg of the resistors puts through) and heat up the solder pad a few seconds. This will improve the adhesion of the solder tin a little bit.

[![Apply solder tin to the solder pad](img/PCB-soldering-guide/tnapply_solder_to_solder_pad.jpg)](img/PCB-soldering-guide/apply_solder_to_solder_pad.jpg)

While still holding the tip of your solder iron against the solder pad apply some solder tin onto it. Move the solder tin a little bit around the leg of the resistor so that it forms a little closed blob on the solder pad with the leg of the resistor in the middle.

| [![Apply solder tin to the solder pad](img/PCB-soldering-guide/tncut_resistor_leg_01.jpg)](img/PCB-soldering-guide/cut_resistor_leg_01.jpg) | [![Apply solder tin to the solder pad](img/PCB-soldering-guide/tncut_resistor_leg_02.jpg)](img/PCB-soldering-guide/cut_resistor_leg_02.jpg) |
| --------------------------------------------------------------- | --------------------------------------------------------------------- |
| Bend the legs of the resistor back to almost straight and cut off the legs. | Now it looks nice and clean.                                          |

After the solder tin has been applied to the solder pad bend the legs of the resistor back to about straight and cut off the leg as close to the PCB as possible with a side cutter. Now the PCB looks nice and clean.

## Leds on PCB's

Leds can be soldered in almost the same way as resistors except one important difference: polarity does matter! Also the legs of leds are mostly a bit more sturdy and thus a bit harder and more dangerous to cut off. It is best to wear safety glasses while cutting of the legs of leds or create an safe environment that legs can't shoot to your eyes.

How do you recognize what is the positive side and what is the negative side of a led?

| [![Image of an led. See below for a description.](img/PCB-soldering-guide/tnled_cathode_anode_with_description.jpg)](img/PCB-soldering-guide/led_cathode_anode_with_description.jpg) | [![Image of a led on a PCB. See below for a description.](img/PCB-soldering-guide/tnled_on_PCB_with_description.jpg)](img/PCB-soldering-guide/led_on_PCB_with_description.jpg) |
| --------------------------------------------------------------- | --------------------------------------------------------------------- |
| Image of an led. See below for a description.                   | Image of a led on a PCB. See below for a description.                 |

Leds do have a long leg and a short leg. The long leg is called the anode and is the positive side of the led. The short leg is called the cathode and is the negative side. The symbol below the led on the photo (with only the led) describes the orientation.

Another way on most 5 mm leds to recognize the negative side is a flat side on the led. This flat side is also commonly used for the silk markings on a PCB so that you now how to place your led on the PCB. As you can see on the above photo (with the led on the PCB) the flat side of the led is perfectly aligned with the flat part of the mark on the PCB.

The best way to remember which side is which is to remember that the long side is the positive side (+) and the short side the negative side (-). Also it is good to remember that on a 5 mm led the flat side of the led itself is the negative side (-).

The second photo shows the led hovering a bit above the PCB but you decide how high the PCB hovers above your PCB. To accomplish that: bend the legs in a way there that there is space between the led itself and the PCB, turn over the PCB so that the led hangs on the PCB, solder the led and then cut away the excess on that side of the PCB. It is common that leds are put directly to the PCB instead of hovering. But now you know that there are other options to.

On the Dice Tower PCB it is advisable to bend the legs in an angle of 90 degrees so that the leds can shine to the right of the PCB. Please pay attention to which side the legs got bend so that the negative and positive sides can get into the correct holes of the PCB instead of reversed.

## Work in progress...

More text has yet to come...