# Sketch settings
This page describes the settings that can be changed in the sketch.

## Eye leds
```c++
const int eyeIdleIntensity = 20;
```
This sets the intensity for the eyes on a scale of 0 to 255 when the eyes are idle.
```c++
const int eyeActiveIntensity = 255;
```
This sets the intensity for the eyes on a scale of 0 to 255 when the eyes are active.
```c++
const int eyeActiveDuration = 3000;
```
This sets how longs the eyes should stay active on a detected dice.