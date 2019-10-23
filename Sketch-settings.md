![Work in Progress. This Wiki is not finished yet and thus may contain incomplete or incorrect information. Once finished this message will be removed.](img/wiki_work_in_progress.png)

This page describes the settings that can be changed in the sketch.

## Eye leds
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

## Fire leds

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

## Configuration led
### Single click
```c++
const int configLedSingleClickDurationOn = 200;
```
This sets how long the configuration led should stay on after a single click on the configuration button has been performed.
The value should be provided in milliseconds.

### Long click
```c++
const int configLedLongClickDurationOn = 1000;
```
This sets how long the configuration led should stay on after a long click on the configuration button has been performed.
The value should be provided in milliseconds.

### Double click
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