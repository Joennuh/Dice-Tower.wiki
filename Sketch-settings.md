![Work in Progress. This Wiki is not finished yet and thus may contain incomplete or incorrect information. Once finished this message will be removed.](img/wiki_work_in_progress.png)

This page describes the settings that can be changed in the sketch.

## Defines

The defines in this section defines very general settings. They don't need to be changed but you can do so if really needed.

### ifdef ESP32

This section holds the defines for the MH-ET LIVE ESP32 MiniKit. From `#define LED_CONFIG 26` to `#define ANALOG_RANDOMSEED 36` the default settings use the pins on the MH-ET LIVE ESP32 MiniKit that have exactly the same layout as the Wemos D1 mini / Wemos D1 mini pro.

```c++
#define LED_CONFIG 26
```
Define the GPIO number for the configuration led. The default is set to `26`.

----------------------------------------

```c++
define LED_EYE1 22
```
Define the GPIO number for Eye 1. The default is set to `22`.

----------------------------------------

```c++
#define LED_EYE2 21
```
Define the GPIO number for Eye 2. The default is set to `21`.

----------------------------------------

```c++
#define LED_FIRE1 19
```
Define the GPIO number for campfire led 1. The default is set to `19`.

----------------------------------------

```c++
#define LED_FIRE2 23
```
Define the GPIO number of campfire led 2. The default is set to `23`.

----------------------------------------

```c++
#define LED_FIRE3 5
```
Define the GPIO number of campfire led 3. The default is set to `5`.

----------------------------------------

```c++
#define BTN_TRIGGER 17
```
Define the GPIO number for the trigger system (button or data signal from sensor). The default is set to `17`.

----------------------------------------

```c++
#define BTN_CONFIG 18
```
Define the GPIO number for the configuration button. The default is set to `18`.

----------------------------------------

```c++
#define ANALOG_RANDOMSEED 36
```
Define the GPIO number of a analog pin to catch noise fot the random generator from. The default is set to `36`.

----------------------------------------

```c++
#define LED_DISPLAY_INDICATOR 14
```
Define the GPIO for the indicator led on the display module. The default is set to `14`.

----------------------------------------

```c++
#define LED_SMD1 4
```
Define the GPIO number on which SMD led 1 on the PCB is connected (or a normal led on other PCB's, breadboards, etc.). The default is set to `4`.

----------------------------------------

```c++
#define LED_SMD2 0 // SL2 on PCB
```
Define the GPIO number on which SMD led 2 on the PCB is connected (or a normal led on other PCB's, breadboards, etc.). The default is set to `0`.

----------------------------------------

```c++
#define SCREEN_SCK 27
```
Define the GPIO number on which the `SCK` / `SCL` of the SSD1306 display on the display module is connected to. The default is set to `27`.

----------------------------------------

```c++
#define SCREEN_SDA 25
```
Define the GPIO number on which the `SDA` of the SSD1306 display on the display module is connected to. The default is set to `25`.

----------------------------------------

```c++
#define BTN_UP 35
```
Define the GPIO number on which the up button of the display module is connected to. Default is GPIO `35` which is input only and don't have an internal pull-up resistor. See <https://desire.giesecke.tk/index.php/2018/07/06/reserved-gpios/> for meer information on this topic.

----------------------------------------

```
#define BTN_SELECT 33 // Has internal pull-up
```
Define the GPIO number on which the select button of the display module is connected to. The default is set to `33`.

----------------------------------------

```c++
#define BTN_DOWN 34
```
Define the GPIO number on which the down button of the display module is connected to. Default is GPIO `34` which is input only and don't have an internal pull-up resistor. See <https://desire.giesecke.tk/index.php/2018/07/06/reserved-gpios/> for meer information on this topic.

### else

This section holds the defines for the Wemos D1 mini and Wemos D1 mini pro.

```c++
#define LED_CONFIG D0
```
Define the GPIO number for the configuration led. The default is set to board definition `D0`.

----------------------------------------

```c++
define LED_EYE1 D1
```
Define the GPIO number for Eye 1. The default is set to board definition `D1`.

----------------------------------------

```c++
#define LED_EYE2 D2
```
Define the GPIO number for Eye 2. The default is set to board definition `D2`.

----------------------------------------

```c++
#define LED_FIRE1 D6
```
Define the GPIO number for campfire led 1. The default is set to board definition `D6`.

----------------------------------------

```c++
#define LED_FIRE2 D7
```
Define the GPIO number of campfire led 2. The default is set to board definition `D7`.

----------------------------------------

```c++
#define LED_FIRE3 D8
```
Define the GPIO number of campfire led 3. The default is set to board definition `D8`.

----------------------------------------

```c++
#define BTN_TRIGGER D3
```
Define the GPIO number for the trigger system (button or data signal from sensor). The default is set to board definition `D3`.

----------------------------------------

```c++
#define BTN_CONFIG D5
```
Define the GPIO number for the configuration button. The default is set to board definition `D5`.

----------------------------------------

```c++
#define ANALOG_RANDOMSEED A0
```
Define the GPIO number of a analog pin to catch noise fot the random generator from. The default is set to board definition `A0`.

## Settings

```c++
const int pwmFreq = 5000;
const int pwmResolution = 8;
```
ESP32 / MH-ET LIVE ESP32 MiniKit specific settings for PWM. You do not need to change these settings.

----------------------------------------

```c++
const int eyeIdleIntensity = 20;
```
This sets the intensity for the eyes on a scale of 0 to 255 when the eyes are idle.

----------------------------------------

```c++
const int eyeActiveIntensity = 255;
```
This sets the intensity for the eyes on a scale of 0 to 255 when the eyes are active.

----------------------------------------

```c++
const int eyeActiveDuration = 3000;
```
This sets how longs the eyes should stay active on a detected dice.

----------------------------------------

```c++
const int eyeBlinkShortOn = 100;
```
This sets the duration of the on state of the eyes during blinking.
The value should be provided in milliseconds.

----------------------------------------

```c++
const int eyeBlinkShortOff = 100;
```
This sets the duration of the off state of the eyes during blinking.
The value should be provided in milliseconds.

----------------------------------------

```c++
const int eyeBlinkAmount = 3;
```
This sets the amount of blinks of the eye when a dice is detected.
The value should be provided in milliseconds.
When the provided amount of blinks is reached before the eyes active duration set in `eyeActiveDuration` has been reached the eyes will stay permanently lit until the duration has reached.

----------------------------------------

```c++
const int pwmEyesChannel = 0;
```
Defines the PWM channel to use for both eyes. ESP32 / MH-ET LIVE ESP32 MiniKit only. You do not need to change this.

----------------------------------------

```c++
const int fireMinIntensity = 0;
```
This sets the minimum intensity for the campfire flickering.
The value should be provided on the scale of 0 to 255.

----------------------------------------

```c++
const int fireMaxIntensity = 255;
```
This sets the maximum intensity for the campfire flickering.
The value should be provided on the scale of 0 to 255.

----------------------------------------

```c++
const unsigned long fireFlickeringSpeed = 75;
```
This sets the interval before a new random chosen intensity will be set for a campfire led.
The value should be provided in milliseconds.

----------------------------------------

```c++
const int pwmFire1Channel = 1;
const int pwmFire2Channel = 2;
const int pwmFire3Channel = 3;
```
Defines the PWM channels to use per campfire led. ESP32 / MH-ET LIVE ESP32 MiniKit only. You do not need to change this.

----------------------------------------

```c++
const int pwmSL1Channel = 4;
const int pwmSL2Channel = 5;
```
Defines the PWM channels to use per SMD led. ESP32 / MH-ET LIVE ESP32 MiniKit only. You do not need to change this. Currently the SMD leds do not have a special function and act as additional campfire leds.

----------------------------------------

```c++
const int configLedSingleClickDurationOn = 200;
```
This sets how long the configuration led should stay on after a single click on the configuration button has been performed.
The value should be provided in milliseconds.

----------------------------------------

```c++
const int configLedLongClickDurationOn = 1000;
```
This sets how long the configuration led should stay on after a long click on the configuration button has been performed.
The value should be provided in milliseconds.

----------------------------------------

```c++
const int configLedDoubleClickDurationOn = 200;
```
This sets how long the configuration led should stay on during the on state of blinking after a double click on the configuration button has been performed.
The value should be provided in milliseconds.

----------------------------------------

```c++
const int configLedDoubleClickDurationOff = 200;
```
This sets how long the configuration led should stay on during the off state of blinking after a double click on the configuration button has been performed.
The value should be provided in milliseconds.

## ESP32 / MH-ET LIVE ESP32 MiniKit only settings
```c++
int screenContrast = 255; // OLED screen contrast
```
Initial contrast / brightness of the SSD1306 display on the display module. Range of 0 to 255.

----------------------------------------

```c++
unsigned long screenI2CBusSpeed = 0;
```
Set the I2C bus speed. On some hardware combinations this might speed up display animations. While testing the Dice Tower project we didn't see any improvement and left it on the default. You can set the default with `0`. Any other value will set the bus speed to that value. For more information on this topic please see the documentation at <https://github.com/olikraus/u8g2/wiki/u8g2reference#setbusclock>.

----------------------------------------

```c++
int screenMode = 0;
```
Set the initial display mode. After booting the Dice Tower the display will show you the screen you defined here. Currently there are 2 modes:

| Value | Mode description |
| :---: | :--------------- |
|   0   | Dice detection   |
|   1   | Virtual dice(s)  |

----------------------------------------

```c++
int diLedMode = 0;
```

Sets the initial mode of the indicator led on the display module. The 3 possible modes are:

| Value | Mode description          |
| :---: | :------------------------ |
|   0   | Reply to button presses.  |
|   1   | Contionous on             |
|   2   | Continous off             |

----------------------------------------

```c++
int diLedIdleIntensity = 255; // Idle intensity of display indicator led
```
Sets the intensity of the indicator led on the display module when no button is pressed. The range is 0 to 255. `0`is off and `255` is the brightest.

----------------------------------------

```c++
int diLedActiveIntensity = 10; // Active intensity of display indicator led
```
Sets the intensity of the indicator led on the display module when a button is pressed. The range is 0 to 255. `0`is off and `255` is the brightest. The default of `10` will dim the led while a button press is detected.

----------------------------------------

```c++
int diLedSingleClickDurationOff = 300;
```
This sets how long the indicator led on the display module should stay off / dim after a single click on one of the buttons of the display module has been performed. The value should be provided in milliseconds.

----------------------------------------

```c++
int diLedLongClickDurationOff = 1000;
```
This sets how long the indicator led on the display module should stay off / dim after a long click on one of the buttons of the display module has been performed. The value should be provided in milliseconds.

----------------------------------------

```c++
int diLedDoubleClickDurationOff = 200; // How long in milliseconds should the display indicator led stay off in the on state of blinking after a double click on one of the buttons on the display module.
```
This sets how long the indicator led on the display module should stay off / dim during the off state of blinking after a double click on on of the buttons of the display module has been performed. The value should be provided in milliseconds.

----------------------------------------

```c++
int diLedDoubleClickDurationOn = 200; // How long in milliseconds should the display indicator led stay on in the on state of blinking after a double click on one of the buttons on the display module.
```
This sets how long the indicator led on the display module should stay on during the on state of blinking after a double click on on of the buttons of the display module has been performed. The value should be provided in milliseconds.

----------------------------------------

```c++
int selectedDiceType = 2;
```
Sets the initial virtual dice type. The default is `2` (Mansions of madness). The available modes are:

| Value | Mode description    |
| :---: | :------------------ |
|   0   | Cube                |
|   1   | Octahedron          |
|   2   | Mansions of madness |
|   3   | Dodecahedron        |
|   4   | Icosahedron 1 - 10  |
|   5   | Icosahedron 1 - 20  |

----------------------------------------

```c++
int selectedAmountOfDices = 4;
```
Sets the amount of virtual dices. Substract 1 of the amount of dices you want to have. This is to prevent array index issues. The default is `4` (5 dices). The available modes are:

| Value | Mode description |
| :---: | :--------------- |
|   0   | 1 dice           |
|   1   | 2 dices          |
|   2   | 3 dices          |
|   3   | 4 dices          |
|   4   | 5 dices          |
|   5   | 6 dices          |
|   6   | 7 dices          |

## The rest of the sketch

Any other variable doesn't need to be changes unless you want to change the working of the sketch.