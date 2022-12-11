The automated part of the software that controls the lights can only be altered by recoding and downloading the new code to the Arduino.

The current project is to enable the user to override the programmed behaviour by altering some of the data stored about the lights.

The User IO branch has more or less been completed by 11 December, but it just stores the chosen commands rather than performing them.

The User Editing branch has not been completed yet. Some of it has been coded, but the part that has been coded doesn't edit.

What it does is examine the existing state of a single light in terms of its 3 values of red, green & blue instensity.

The idea is that changing the color of a light should not require inputing values for red, green, and blue, but instead it should be possoble to move the values around a color wheel.

Colors can be represented by a wheel (a circular flat space like a dinner plate) where pure red is at the top (12 o'clock), pure green is 120 degrees clockwise from there (4 o'clock) and pure blue is another 120 degrees from there (8 o'clock).

Using the button input, the idea is to be able to move the color around that wheel without having to input any numbers.

To able to do this means knowing where on the wheel we are starting from. This isn't obvious.

The different colors are obviously unique. With R,G & B values there is only one place on the wheel they can be, but how do we work out that position starting from an arbitrary 3 values of RGB?

Hours of looking at color values on a color wheel I noticed a pattern.

I wrote code based on that pattern and now the software can determine the approximate position on the wheel for any arbitrary values of RGB. This is called the Color Wheel Position. This then determines which value (out of the 3 R or G or B) needs to be altered and whether it should go up or down.

That code is fairly complicated.

The next step which should be easier is to take the commands from the IO branch and change the displayed color.

In addition edits are expected for all of the following variables:

Hue
Intensity - there is a limit to this without changing hue
Saturation - there is a limit to this without changing hue

Probability of switching on if off
Probability of switching off if on

Length of day (when lights are all off)
Length of sunrise
Length of sunset

Amount that a light flickers (to simulate movement inside the building)

The user IO code has been merged into the editing file. It is now possible to select an LED, see the one selected illuminated while all others are off, to step through them to select one and then to move the hue of the led through the colorwheel from its initial hue and then select the new value which is stored. (Dec 11 2022)

Lots more to do
