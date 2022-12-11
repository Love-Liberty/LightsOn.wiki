**Basic concepts are not well explained**

When using the Arduino software for programming the Arduino microcontroller much of the complexity is hidden. Here are some things that we should know that are not often mentioned.

The Arduino software (so called "IDE") tries to make things simple, but in the process caused me some confusion.

Why isn't there a semicolon after lines of code that start with 

`#Define `

Why is

`Serial.print`

written with an upper case S ?

Why doesn't the reference of the language include lots of things that other people use in their code?

Why if I use the same code in a different code editor such as Visual Studio Code (VSC) does it light up with red error messages when the code worked in the Arduino IDE ?

Okay.

We are coding in a language called C++, but it has been altered by Arduino to include several things designed by Arduino. Serial.print is one of those. It isn't in C++ and Arduino have used an upper case S to make it look a bit different to normal c++ commands.

These special versions are collectively called the "Arduino environment." Anyone can use these in their own code even if they aren't coding for Arduino hardware. To do this they must put in their code file the following:

`#include <Arduino.h>`

If you use the Arduino IDE (their own code editing software) they don't require that #include statement. This is why if you copy the code into a different editing software, such as VCS, it produces lots of red warnings because it doesn't recognise some of the words.

The reason the #include statements don't need semicolons after them is because these # lines are also not C++. They don't follow the rules of C++.

Anything that starts with # is removed before the C++ compiler works on the file. 

The # statements are for something called a pre-compiler and it doesn't search for semicolons.

**Variables and constants names**

The compiler never gets to see constant names. They are removed by the pre-compiler which swaps the actual values in place of the names. The names of constants are only for us humans.

The Arduino never gets to know the variable names. Those names cease to exists when compilation takes place. The Arduino deals with memory addresses not symbolic names. We humans prefer symbolic names to memory addresses.

**C++ and character variable**

C++ is very picky about characters. Especially things like  `char name = "Harry";`  That as a declaration and definition is okay, but don't even try to do this:  `name = "Harry";`  Why is the 2nd one not allowed? That's how you play WordWang. The first one as a defintion is allowed and you can print name out and get `Harry` as hoped for. But don't ask for the first letter to be printed on its own. Don't try to read the individual letters. Not permitted. And don't try to compare `name == arrayofnames[i]`. Why? Who knows, themz the rulz.

There is a library that allows lots of manipulation of character arrays called strings, but it is extra and this project didn't use it because it takes up more memory with things that aren't relevant.

Oh and note that `name = "harry";`   but `name ='H';`  Single quote for single char, double for more.

In the early days of my learning to code I wondered why I couldn't get the computer to print out the name of a variable. Such as

`print(nameof(a); valueof(a))`  It took a while for me to realise that the computer didn't know the name of the variable. It just had a memory address and the contents of that memory. So I can ask it to print the address and contents, but not the name because the computer was never told the name.
`print (&a, a)` would be the kind of thing although not in Arduino or c++ In arduino: `Serial.print(&a); Serial.print(a)` although that will be a mess as it won't tell you what they are and there isn't any space between them when it prints.

**Using separate files**
This has caused me much annoyance. I want to use separate files in a project because I have 3 clearly semi-indpendent parts and would find things more easily if separate, but I had a lot of compiler problems with multiple definitions.

I moved all the declarations in a  `declarations.h` file. Each file had to know about this is they then had `#include "declaration.h"` typed in. If they didn't have this the compiler went red with errors for undeclared variables.
*(Note that this being my own file the synatx uses double quotes and not angle brackets)*

The compiler, instead of being red with undeclared variables was now red and refusing because of `duplicate definitions`

Remove the #include produces the errors of undeclared variables, but including the .h file causes duplicate definitions.

Hours of searching on line and reading incromprehensible explanations later I think I finally understood, maybe.

First a subtle distinction between declarations which can be duplicate or more without problem and definitions which are only allowed once.

I think that most of the # statements can be duplicated without a problem. Also anything with constants is okay. Neither of these get into the compiler so it doesn't react to them, but if you assign a value to a variable then there will be trouble.
I don't know if just declaring it without assigning is acceptable or whether these have special rules.

I abandoned all hope and although I kept the declarations.h file I merged two of the files rather than continue to struggle with this error.

Someday I may learn how to do it properly and then be as inacapable as experts to explain it clearly to others.



