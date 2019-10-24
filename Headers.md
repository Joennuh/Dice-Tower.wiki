![Work in Progress. This Wiki is not finished yet and thus may contain incomplete or incorrect information. Once finished this message will be removed.](img/wiki_work_in_progress.png)

## Navigation

| Previous page                      |                          Next page |
| :--------------------------------- | ---------------------------------: |
|                 [Buttons](Buttons) | [DB 9 serial socket](DB9-serial-socket) |

## Introduction

Headers are mostly meant to easily attach and detach objects to and from each other. Male headers (pins) or mostly used to attach dupont cables to. Dupont cables do have female connectors on them. Female headers are mostly used to connect male breadboard cables to or to attach modules to.

Headers are in several different sizes. Most common are single rows 40 pins (often refered as 1 x 40) and double rows 40 pins (often refered as 2 x 20, 2 rows of 20 pins). Low profile female headers are mostly used to have a simple and easy to use as a socket for IC's (Integrated Circuits, often refered as "chips").

In the main PCB of the Dice Tower project we use 6 pins male header for the `Power output` and `TRIGGER / DATA IN`. It is advisable to use any other hole on the left side of the main PCB to directly sodler wires to. If you want to easily attach and detach wires you could use dupont cables and solder a double row 2 x 32 male header to the whole row of holes on the left side of the main PCB.

To attach a Wemos D1 mini (pro) or MH-ET LIVE ESP32 MiniKit to the main PCB we use 2 pieces of double row 2 x 10 female header. They will be places from `GND` / `TX` to `CLK` / `SD0` and from `RST` / `GND` to `SD3` / `CMD`.

## Male headers
Male headers are sometimes quite difficult to solder to a PCB. They often get soldered tilted to the PCB. Sometimes it helps to press the long side of the male headers in a little piece of foam, place the PCB on top of the male header and support the rest of the PCB with other materials. Other times it is a second hand / third hand that can be handy to hold the male headers and PCB in place while soldering. Especially when the male headers are short (e.g. only 2 pins) having good helping tools is great.

| [![1 x 2 male header and little piece of foam](img/PCB-soldering-guide/tnheader_male_01.jpg)](img/PCB-soldering-guide/header_male_01.jpg) | [![Press the long side of the male header in the foam](img/PCB-soldering-guide/tnheader_male_02.jpg)](img/PCB-soldering-guide/header_male_02.jpg) |
| --------------------------------------------------------------- | --------------------------------------------------------------------- |
| 1 x 2 male header and little piece of foam                      | Press the long side of the male header in the foam                    |

As you can see in the example photos above I pressed the long side of the male headers in the foam to hold the male headers in place.

| [![The PCB can be placed over the short side of the male header.](img/PCB-soldering-guide/tnheader_male_03.jpg)](img/PCB-soldering-guide/header_male_03.jpg) | [![Now you can solder 1 leg of the male header.](img/PCB-soldering-guide/tnheader_male_04.jpg)](img/PCB-soldering-guide/header_male_04.jpg) |
| --------------------------------------------------------------- | --------------------------------------------------------------------- |
| The PCB can be placed over the short side of the male header.   | Now you can solder 1 leg of the male header.                          |

Now you can place the PCB on the short side of the male header. Ofcourse you need to place the male header on the correct holes opf the PCb where you want to solder the male headers to. Support other parts of the PCB so that you have a flat leveled PCB. Now you can solder 1 leg of the male header. With long male headers (e.g. 1 x 5) it is advisable to first solder the ends of the row. In this way it is a bit easier to correct your soldering if the legs gets soldered tilted to the PCB. If you have enough confidence that you solder the male legs straight to the PCB you can solder all legs directly.

[![A bit tilted male header.](img/PCB-soldering-guide/tnheader_male_05.jpg)](img/PCB-soldering-guide/header_male_05.jpg)

If you accidentally soldered the male header tilted it can be a hassle to get them straight to the PCB. That is why I advised in the text above to only solder one leg or the legs on the end of the male header. In this way you can correct the tilt more easily.

[![A possible solution to make the tilted male header straight.](img/PCB-soldering-guide/tnheader_male_06.jpg)](img/PCB-soldering-guide/header_male_06.jpg)

On the photo above only one leg of the 1 x 2 male header is soldered. Since this male header is so tiny you almost can't correct the tilt without proper tools. I have chosen to let my helping hand / third hand hold the PCB vertically, hold the long side of the male headers with a pincers and melt the solder tin with the soldering iron in my other hand. While the solder tin melts you can move the male header with the pincers and move away the soldering iron when the male header is correctly placed in your opinion. When you are sure about the placement you can solder all remaining legs of the male header.

## Female headers

Female headers do a bit like male headers as it comes to soldering them. You can't push female headers in foam so you'll need other ways to support the headers and PCB while soldering.

One way to support headers is to put 2 seperate header rows upside down on your table and place the PCB on top of it with the side on which the header has to be solder facing down to your table ofcourse. Again it is advisable to solder only the legs on the end of the header rows so that you can more easily adjust the header row.

If there is no pair of header rows to solder together then you need to find another way to support the header and PCB. You cna place something of the same height of the header row to support a part of the PCB while soldering. Another solution is to use a helping hand / third hand of which 2 hands hold the PCB horizontal and a 3rd leg holds the header row in place below the PCB.

### Soldering female headers with the help of a module with male headers

My favorite way to hold header rows in correct place is to first solder the male headers to the module I want to attach later on on the PCB.  The best way to solder the male headers straight to that module is to use a breadboard for it.

| [![Attach the female header to the male pin header of the module and place it on the PCB.](img/PCB-soldering-guide/tnheader_female_01.jpg)](img/PCB-soldering-guide/header_female_01.jpg) | [![Turn everything upside down.](img/PCB-soldering-guide/tnheader_female_02.jpg)](img/PCB-soldering-guide/header_female_02.jpg) |
| --------------------------------------------------------------- | --------------------------------------------------------------------- |
| Attach the female header to the male pin header of the module and place it on the PCB. | Turn everything upside down.                       |

After that I push the female part of the female header row on the male header pins and then place the main PCB on top of that.

| [![Solder the first leg of the female header.](img/PCB-soldering-guide/tnheader_female_03.jpg)](img/PCB-soldering-guide/header_female_03.jpg) | [![Solder the last leg of the female header. You can hold the PCB in place with your middle fingers for example.](img/PCB-soldering-guide/tnheader_female_04.jpg)](img/PCB-soldering-guide/header_female_04.jpg) |
| --------------------------------------------------------------- | --------------------------------------------------------------------- |
| Solder the first leg of the female header.                      | Solder the last leg of the female header. You can hold the PCB in place with your middle fingers for example. |

Now it is more easily to hold the PCB in its place with one of your fingers in 1 spot while holding another part of the PCB in place in another spot. Then it is best to start solder only the legs on the begin and end of the female header. In that way you can correct the tilt of the header row as described above at the male header section.

| [![Now solder the rest of the legs of the female header.](img/PCB-soldering-guide/tnheader_female_05.jpg)](img/PCB-soldering-guide/header_female_05.jpg) | [![This can be the final result for the female headers.](img/PCB-soldering-guide/tnheader_female_06.jpg)](img/PCB-soldering-guide/header_female_06.jpg) |
| --------------------------------------------------------------- | --------------------------------------------------------------------- |
| Now solder the rest of the legs of the female header.           | This can be the final result for the female headers.                  |

If you have placed the female headers correctly you can solder the rest of the pins of the female header. If all went well the final result for the female headers could looks omething like the result on the photo above on the right.


