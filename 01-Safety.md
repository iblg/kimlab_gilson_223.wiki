## Human safety considerations

There are three major risks associated with this instrument: chemical exposure, pinches/crushes, and needle sticks.

### Pinch/crush and needle stick
To mitigate risks around pinch/crush and needle sticks, wear eye protection and other appropriate PPE.Don't put any part of your body or clothing within reach of the arm when it is moving. Ensure clothing and long hair are kept well clear of the instrument.

### Chemical exposure
Since the arm is dispensing experimental liquids, there is risk of chemical exposure.

Make sure:
* all tubes are well-connected
* tubes drain to appropriate waste or sampling containers
* the needle is not dripping fluid onto the instrument during the experiment
* drain hoses are connected to waste containers with appropriate connectors.
* waste containers do not overflow or tip over
* waste containers are set in secondary confinement trays
* tubes will not snag on equipment, including on your benchtop, when it moves.
* there is enough slack in the tubing to allow full arm travel.

### Safety during testing
There is currently no digital twin for python-based coding. Consequently, the only way to test out your run sequence is to execute it with the robot. This comes with a high probability of crashes. While testing, it is required to disconnect the needle from the robotic arm by unscrewing the single thumbscrew holding the needle assembly to the arm. Only after the full sequence has been tested is it acceptable to reattach the needles.

>This bug was found when the robot was given the `move_to_home` function, which returns the robot arm to its home position at low speed. During its low speed movement, the next command arrived and was ignored, and the needles descended to low z position, crashing the instrument. If your waste position is at the home position, using the `move_to_xy(0,0)` command will allow faster movement.

Commands may be ignored if they are received while the robot is moving. To avoid unintended consequences, use wait_for_movement_to_complete commands (or sleep commands) to prevent the code from sending the next command before the robot is ready to receive it.