**User input output**

The 1602 LCD display has 16 columns (numbered 0 to 15 from left to right) and two rows (numbered 0 at top, and 1 at bottom).

The hardware we are using incorporates 6 push button momentary contact switches. These are marked

                  Up

    Select  Left     Right Reset*

                Down

The product is a standard Arduino 'shield' (A product that clips on top of an Arudino UNO with pins making direct connection.) However the shield cannot by used with this direct connection as the project needs access to some of the Arduino output pins to connect the lights. The lights are programmable LEDs.

The User IO uses the Select, left, Up, Down & right buttons for navigation through menus and for accepting user commands. As the shield is not directly connected the *Reset button could also be used, but as of 11 Dec it has not been used.

The User IO part of the project just displays menus and responds to the user input. It does not carry out the commands. (The command performance is in the editing branch.)

At first a complicated system of text searching was developed that meant the software could identify the menu lables stored in char arrays. It would find the next label, parse it and highlight it. The several labels were displayed at the same time. A single button click moved from one to the next. This used menu char arrays and pointers.

This was later changed to a simpler code which is a bit less appealing visually. This greatly reduced code complexity & memory need. There are no arrays because the text is written as literal constants, they are not compared or parsed because they only display 1 value at any time and there are no pointers needed.

The Dec 11 version only display one menu item at a time and does not require the software to parse the text.

Much easier to code, but the earlier version was fully coded, but very large.

Problems of c++ rules over comparing char literals and the difference between what was permitted on the Woki simulator compared to what isn't permitted in Visual Studio Code caused a lot of online searching for info.

The simpler user IO code has been merged into the user editing file. Dec 11 2022