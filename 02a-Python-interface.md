It is posible to run the Kimlab Gilson 223 through Python scripts. 
## SAFETY NOTE
### Remove needle during testing
There is currently no digital twin for python-based coding. Consequently, the only way to test out your run sequence is to execute it with the robot. **This comes with a high probability of crashes.** While testing, it is **required** to disconnect the needle from the robotic arm by unscrewing the single thumbscrew holding the needle assembly to the arm. Only after the full sequence has been tested is it acceptable to reattach the needles.

### Crash potential if commands sent while robot is moving
Commands may be ignored if they are received _while_ the robot is moving. To avoid unintended consequences, use `wait_for_movement_to_complete` commands (or `sleep` commands) to prevent the code from sending the next command before the robot is ready to receive it. 

>This bug was found when the robot was given the `move_to_home` function, which returns the robot arm to its home position at low speed. During its low speed movement, the next command arrived and was ignored, and the needles descended to low z position, crashing the instrument. If your waste position is at the home position, using the `move_to_xy(0,0)` command will allow faster movement.


# Running existing code
Code has to be run inside a Micromamba environment. Micromamba is a package manager, which means it stores specific versions of Python (in this case, a 32-bit Python) inside an `environment`. If you attempt to run the instrument using a more modern version of Python, it won't work.

## Activating your micromamba environment
1. Open Git Bash.
2. Type
`micromamba activate gsioc-win-32` 
and hit enter.
> Git Bash, like other Unix terminal programs, allows `tab` to autocomplete. So if you type `micromamba activate g` and hit `tab`, it will autocomplete. The same goes for when you are navigating around different folders. Tab to complete is your friend!
3. If you get no error messages, you have successfully activated the environment.
> If you close the Git Bash window (or open another Git Bash window), the environment will not be active. Follow the above steps to activate it again.

## Navigating to your (existing) code
You can navigate through File Explorer, and then open a Git Bash window in that current folder, but I recommend navigating using Git Bash.

The syntax is a little obscure, but you can find a basic list [here](https://mally.stanford.edu/~sr/computing/basic-unix.html). 

1. With Git Bash open, enter `cd`. This will return you to the home location (in case you opened Git Bash in another location).

2. Enter
`cd <the path to your file>` 
to navigate to the file. The first examples of scripts are stored at `/c/Users/uvcom/dev/kimlab_gilson_223/methods/claire`. 
To navigate there from an arbitrary place on the hard drive, you would simply enter

`cd /c/Users/uvcom/dev/kimlab_gilson_223/methods/claire/`

3. Enter
`ls`
to list everything that is in the current folder.
4. Enter
`python name_of_your_file.py`
to run the program.
5. Sit back and enjoy.

# Installation
Should you wish to install this package on a computer other than the Kim Lab Lenovo computer, simply clone the repo. 
Navigate into it in your terminal program. Activate your micromamba environment, and enter
`python -m pip install -e .`

# Writing new code

## General principles
The functions that mediate between the code and the instrument are contained in the file `basic_gsioc.py`. Each one takes in a string as an argument, converts it to some kind of machine language, and passes it on to the instrument. These were provided to us by Gilson. All the other `.py` files were written by Kim Lab members (mostly Ian Billinge). 

The code provided by Gilson is written in 32-bit Python, which is extremely outdated. This means that everything has to be written in 32-bit python. Many common packages (numpy, matplotlib, etc) are difficult to install in a 32-bit version (if not impossible). Code should minimize use of outside packages and prioritize native Python syntax. If you need to do data manipulations or visualizations, create a new Micromamba environment.

## Where to find existing functions
Existing general purpose functions exist at `/c/Users/uvcom/dev/kimlab_gilson_223/src/kimlab_gilson_223`. Documentation is rather sparse currently (2026/03), but the code is written in a verbose and hopefully user-friendly manner. Since the fundamental functions in `basic_gsioc.py` take strings as arguments, many of the other functions return the command string that will make the machine do the desired movement.

## Importing `kimlab_gilson_223` functions into your Python file
As long as you are operating in the `gsioc-win-32` environment (or any other conda or mamba environment where you have gone through the above installation instructions), the package will be installed. Simply import as you would a particular function from another package. For example,
`from kimlab_gilson_223.move import move_to_home`
## Logging
By default, every time a method in the `kimlab_gilson_223` Python package is run, a log file is saved at `/c/Users/uvcom/OneDrive/Desktop/gilson223_logs`.
This provides a time stamped record of what commands were passed to the instrument.
> Currently (2026/03), human-style verbose logging is not supported, but we are working on it.