Programming when I started meant using a crude text editor. Typos and syntax errors were commonplace and only showed up when trying to compile or run the code.

The modern IDE is a massive improvement on using a text editor.

# A future IDE that is possible to create now.

I see a display that looks like a map. It is a map of all my projects arranged around the screen and which can be rearranged into different groupings (different "continents" using the map analogy) by categorising them by language or by date or by size or by subject. Click a category and the map changes listing the projects into distinct continents. This is a visual display that looks like a map.

If I select a project it takes the whole map and is now split into sections. These can be rearranged to split the function into continents by namespace or by classes. There are lines (bendable wires or tracks) that link a class or namespace to those continents that call it or are called by it.
This is a map that represents one entire project. It is a representation of the files and coding that we currently see in individual files which display in the IDE as text in a window.

Zooming in on a continent shows what look like state boundaries for more detailed division in the code. Each function is a box whose size is related to code length or to number of interactions with other functions. This is like cities inside a state with roads running between them.

The roads are the calls that one function makes on another. Click any road and you can see which functions calls which. Zoom in and you can see the variables (parameters) that they send and return.

When I zoom into a function it expands as a box with an inputs section (parameters) an output section (returns) a list of which functions call this function and which functions this box calls. Also, a list of any globals used and a list of local variables. Clicking on any of the lines/tracks opens the function at the other end of that track. Clicking on any of the listed variables or functions opens that function or details of that variable.

The 'roadways' in and out of the function (like the roads in and out of a city) show where they go to or come from and what variables are passed.

Clicking on a variable highlights all the other roads they are sent on and which functions use them. Clicking on a function highlights all its roads and which functions it interacts with.

Globals show up on all roads and are shown inside the function box. Those that are not used are greyed out. Clicking on a global highlights every function which uses them. 

There is auto formatting of the functions map which brings physically closer together those functions that relate to each other. 

Only when zoomed into a function do we see the code that it contains. If fully zoomed in, this would be presented just like a normal IDE, as text on the screen with line numbers and intellisense etc. But it would also be possible to edit within the smaller window of the box that the function is displayed in which shows its links to other functions.

Most of the time would probably be spent in a map rather than in the current IDE text editor.

The IDE would also highlight duplicated code as a guide to what could be considered to be made into a separate function.

The above is just an idea, which I assume others have already had and may have made a reality somewhere.   
