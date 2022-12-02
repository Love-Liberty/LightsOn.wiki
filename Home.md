# Welcome to the LightsOn wiki!

This is part of a project to use microcontrollers in scale models. The lights on part of the project is to control programmable LEDs to illuminate scale model buildings. The color of the lights can be subtly different in each building. Some can be adjusted to look like 'warm white' and others more light fluorescent or sodium street lights.

The intensity of each can be varied and over time they will switch on and off. 

At sunset they randomly switch on and later some or all can randomly switch off.

During the 'night' the lights flicker as if there is movement inside the rooms.

Control over the variables is through push buttons, an LCD display and multiple menus. 

The existing installation has the random switching on & off, the flickering and the adjustable intensity & color, but only under firmware control. To adjust any values currently requires uploading an altered program by connecting via a USB cable from a computer.

The current work is to put some of that control into the software reacting to user input through push buttons and an LCD screen.

This is based on a common 1602 2 row 16 column LCD screen built in a shield together with 5 momentary contact push buttons connected via a resistor network to the analog A0 pin of the Arduino.

(The first such shield had a faulty button. We shall see if the replacement is better.) 


Models of buildings are enhanced if they have interiors with lights. Real buildings have occupants who move around switching some lights on or off and by moving they cause shadows and variations in the light. Also, different types of light have different colors.

This project tries to simulate that variation in lighting by using programmable LEDs and an Arduino.

The hardware & software have been installed and working in model buildings since 2021.

The next step is to add a control panel & LCD display such that the variables within the software can be altered without having to upload new software. This update began Nov 11 2022.

The layout and a simulation can be seen at Tinkercad https://www.tinkercad.com/things/aeadTduApG7-introduction. (If you look, you have to slide the switch to the ON position.

In the existing Oct 2022 software the slide switch has been replaced with a photoresistor input that turns the lights on or off depending on the room lighting. However that seemed superfluous and has been removed.

The LCD display & menu can be seen in early stage https://wokwi.com/projects/349613619705545298 Dec 2 2022