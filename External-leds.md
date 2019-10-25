![Work in Progress. This Wiki is not finished yet and thus may contain incomplete or incorrect information. Once finished this message will be removed.](img/wiki_work_in_progress.png)

## Navigation

| Previous page                      |                          Next page |
| :--------------------------------- | ---------------------------------: |
| [DB9 serial socket](DB9-serial-socket) |                  [Screws](Screws) |

## Introduction

Soldering leds to a PCB is not very difficult. Soldering wires to external leds and then connect it to a PCB can be a bit more challenging. You need to be able to recognize which wire goes to the positive lead of the led and which one goes to the negative lead of the led. Also getting the wire soldered to the lead can be challenging. I'm still not an expert on this but I share how I solder wires to my external leds.

## Good preparation

In Dutch we have the proverb "een goede voorbereiding is het halve werk" (a good start is half the work). So if you have the right tools and know how to use them you can get a good result in soldering wires to the external leds.

I advise to use a helping hand / third hand with flexible arms. Mine has 5 arms that can hold objects. I bent one of them in a way that it almost touches my table. Then I put a cardboard beneath it to prevent any damage to my table while soldering.

Also cut some shrinking tubes to the correct size to cover the leads of the external leds.

And to distinguish the postive and negative wires from each other it is advisable to use colored wires, preferable black (for negative) and red (for positive). I have only yellow wires so on the examples on this page you should pay a lot attention on which wire should go to which spot on the PCB. You could mark a wire of shrinking tube. Another solution is to directly solder the other end of the wire to the correct spot on the PCB before you proceed with the next wire.

## Soldering wires to the external leds

[![Put solder tin onto the leads of the external led.](img/PCB-soldering-guide/tnExternal_leds_01.jpg)](img/PCB-soldering-guide/External_leds_01.jpg)

First add a little bit of solder tin to the leads of the external led. The amount of solder tin on the photo above is actually a bit to much since you can see a hanging blob of solder tin.. For a little bit beter cohesion you also ad a little drop of solder tin to the metal conductive part of the wire (ofcourse after you stripped the non-conductive part off the wire).

[![Be assured you put a shrinking tube on the wire before you solder the wire to the lead of the external led. ](img/PCB-soldering-guide/tnExternal_leds_02.jpg)](img/PCB-soldering-guide/External_leds_02.jpg)

Be assured that you put a shrinking tube on the wire before you solder the wire to the lead of the external wire. In this specific case we haven't soldered the other end of the wire yet but if we had then we couldn't attach a shrinking tube easily anymore. It is better to always add the shrinking tube first.

[![Shortly press the wire to the lead of the external led with your soldering iron.](img/PCB-soldering-guide/tnExternal_leds_03.jpg)](img/PCB-soldering-guide/External_leds_03.jpg)

Now hold the wire horizontally next to the lead of the external led (which is also placed horizontally) and shortly (about a maximum of 1 second) press the wire to the lead of the led with your soldering iron. Keep your hands very steady until the solder tin looks a little bit less clear. Then try to gentle pull on the wire and see if the wire don't come loose. If it comes loose try to solder it again.

[![This cna be the end result of the wire attached to the lead of the external led.](img/PCB-soldering-guide/tnExternal_leds_04.jpg)](img/PCB-soldering-guide/External_leds_04.jpg)

This can be the result of the wire attached to the lead of the external led. You need to repeat the steps above to solder the other wire too.

## Move the shrinking tube and shrink it

[![Move the shrinking tube to cover the lead of the external led.](img/PCB-soldering-guide/tnExternal_leds_05.jpg)](img/PCB-soldering-guide/External_leds_05.jpg)

Now that the wires are attached to the leads to the external pins you need to move the shrinking tube (that you attached to the wire earlier) to cover the leads of the external led. Please be assured that you can remember which wire is attached to the positive lead of the external led (the long lead) and which one to the negative lead (the short one). This is why colored wires can be helpfull.

| [![Apply heat to the shrinking tube.](img/PCB-soldering-guide/tnExternal_leds_06.jpg)](img/PCB-soldering-guide/External_leds_06.jpg) | [![The shrinking tube will shrink.](img/PCB-soldering-guide/tnExternal_leds_07.jpg)](img/PCB-soldering-guide/External_leds_07.jpg) |
| --------------------------------------------------------------- | --------------------------------------------------------------------- |
| Apply heat to the shrinking tube.                               | The shrinking tube will shrink.                                       |

Apply heat to the shrinking tube. If you can: keep pushing the shrinking tube as close to the led it self as you can without burning your fingers. This is why a heating gun can be helpfull. Since I don't own a heating gun I used a lighter to heat the shrinking tube.

[![The end result of the wire solder to the lead of the external led.](img/PCB-soldering-guide/tnExternal_leds_08.jpg)](img/PCB-soldering-guide/External_leds_08.jpg)

This can be the end result of soldering the wire to the lead of the external led and shrink the shrinking tube on it. Repeat the soldering steps and shrinking tube steps for the other lead. Keep paying attention to which cable is which to be able to solder the positive an negative leads of the led to the correct spots on the PCB! Again: colored wires can be very helpfull in this case!

## Soldering the wires to the PCB

[![Put the wire in the correct hole.](img/PCB-soldering-guide/tnExternal_leds_09.jpg)](img/PCB-soldering-guide/External_leds_09.jpg)

Put the ground / negative wire on the left column of the 2 columns of holes for the leds.

[![Correct spot on the PCB.](img/PCB-soldering-guide/tnExternal_leds_PCB_01.jpg)](img/PCB-soldering-guide/External_leds_PCB_01.jpg)

While writing this soldering guide I don't have the PCB of the Dice Tower yet and thus the photo above isn't correct (it is a photo from another project). The correct spot for the ground / negative wire of the external led is the left column on the `Continous lit leds` section of the PCB. This column is marked with a `-` and is the column for the ground / negative wires of all leds, trigger and power output. Later on the wire of the positive lead of the external led should be soldered to the right of the hole you soldered the previous wire on. This hole is in the column for the positive side of connected components and is marked with a `+`.

[![Onboard leds can be made external](img/PCB-soldering-guide/tnExternal_leds_PCB_02.jpg)](img/PCB-soldering-guide/External_leds_PCB_02.jpg)

When you are not satisfied with having onboard leds you can solder wires of external leds to the spots for onboard leds. The hole on the flat side of the mark is for the ground / negative side of the external led and the other hole is for the positive side of the external led. On out PCB's there are extra marks with `-` (ground / negative) and `+` (positive).

[![Bend the conductive part of the wire to keep it better in place.](img/PCB-soldering-guide/tnExternal_leds_10.jpg)](img/PCB-soldering-guide/External_leds_10.jpg)

Now it is best to turn over the PCB and bend the conductive part of the wire 90 degrees to keep it better in place. To keep the wire even better in place you can use one of the claws of your helping hand / third hand.

[![Apply solder tin](img/PCB-soldering-guide/tnExternal_leds_11.jpg)](img/PCB-soldering-guide/External_leds_11.jpg)

Now apply solder tin to it with your soldering iron. Don't keep your soldering iron to long on the spot because the heat of it can melt the non-conductive part of the thin wrapping wire.

[![End result](img/PCB-soldering-guide/tnExternal_leds_12.jpg)](img/PCB-soldering-guide/External_leds_12.jpg)

This can be the end result of soldering the wire to the PCB. Repeat the above steps for the other wire (the postiive side of the external led).