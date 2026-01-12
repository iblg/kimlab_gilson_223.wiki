# Method Creation Directions

The autosampler runs on methods. Methods are a list of instructions for the instrument to carry out: where to go, how long to wait, and so on. You can call methods multiple times. Each experiment you do probably will involve its own method.

1. Open Trilution LH software. A software window should open up with a username and password. Wait a few seconds while the computer establishes a connection to the instrument.
    * A dialog window will appear in the lower left showing three connections. If that window does not appear, connection to the instrument may not have been established.

    * If connection is not established, try: 
      * Restarting the software
      * Restarting the instrument (power switch is on the back of the 223)
      * Restarting the computer
      * Checking the cable connections

2. Log into the software. 

| Username | Password|
|---|---|
| `Administrator` | _there is no password_ |

3. Click on `Methods`.
4. Set configuration.

    1. Click on load.
    2. Select an existing configuration.

Configurations are the set of instruments we have. Since we own a Gilson 223 Autosampler and a Minipuls3 pump, choose an existing configuration that has those two instruments. If in the future we purchase more instruments, or you are forced to operate one of the instruments without the other, it could be appropriate to use a different configuration.

5. Set tray layout.
    1. Load an existing tray layout. Recommended: use `4x22-vertical`. This represents the instrument with four Code-22 trays, with the sample trays elevated on posts to increase the height of the sample tray.
_Note: the `4x22-vertical` tray layout allocates all wells to sample dispensing, with none for source. If, in the future, some applications require source wells, you will need to define a different Sample Tray._
    2. If defining a new set of trays, for example to accommodate a 3D-printed rack, click on each section sequentially and allocate the wells.

6. Click on `Method` tab.
    1. A blank page should show up. This is a graphical programming environment, a bit like \href[]{https://en.wikipedia.org/wiki/Scratch_(programming_language)}{the Scratch programming language.}
    2. To add things to the method, drag and drop Tasks into the working space.

Tasks can be found in the lower-left window. We don't typically use most of these tasks. In fact, entire folders of tasks are not used, including (currently) all `Liquid Handling` tasks. The most-used are outlined below:

| Name | Description |
| --- | --- |
| `Tweaks/Move To` | Moves the autosampler to either: top z-axis position, home position, xy coordinate pair, or z coordinate. | 
|`Tweaks/Move To Zone`| Moves to a well in the selected Zone (Zone = Source, Inside Rinse, Outside Rinse, Result)|
|`Auxiliary/Wait`|Waits the specified time (_in minutes_).|
|Auxiliary/GSIOC|Sends a GSIOC signal to a designated instrument. GSIOC is a coding-like interface proprietary to Gilson. A list of GSIOC commands is available in the instrument manual and in this wiki.|
		
**Note: To avoid crashes, it is highly recommendable to begin every method with a `Move to: top` command. Otherwise, the machine may move sideways while the needle is in the down position**

7. Add loops. Most methods involve loops. To do this, drag and drop a loop into the main workspace. The loop workspace is on the far right (it will initially be a blank window). To add a `Task` into the loop, click and drag the tasks into the loop workspace. The number of times your loop runs must be set upon loop setup. It is often a good idea to set the number loop iterations as a Variable (see below for Variables).

8. Add Variables. Instead of setting a number, a `Variable` can be assigned to a `Task`. All variables begin with `#`. Examples might be `#number_of_iterations` or `#wait_before_sampling`. 
    1. `Variables` can be changed using the mathematical operators available on the left side. A common one is to iterate a variable. If you have the variable `#x`, it can be iterated upward one by the expression `(#x) = (#x) + 1`.

For example, #