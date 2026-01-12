The table below contains common GSIOC commands. 

These commands can be entered using the GSIOC Utility (icon in the toolbar of the computer's Desktop).

You can incorporate them into your Methods using the GSIOC Task (`Auxilary/GSIOC`).

_Note: the instrument ID is (by default) 10 for the 223 Autosampler and 30 for the Minipuls3 peristaltic pump._

_Note: Buffered commands make the instrument do something. Immediate commands tell the instrument to give you information._


|GSIOC Command | Instrument ID | Buffered/immediate | Description   |
| --- | --- | --- | --- |
|`H`           | `10` | `b` | Sends sampling arm to home position.|
| `X`          | `10` | `i` | Gets current xy-coordinate of arm, measured in tenths of millimeters. |
| `Xxxxx/yyyy` | `10` | `b` | Sends sampling arm to xy-coordinate (xxxx, yyyy), measured in tenths of millimeters.|
| `V0`         | `10` | `b` | Operates three-way valve: sends fluid to recirculation/waste (the port pointing away from the instrument's body)|
| `V1`         | `10` | `b` | Operates three-way valve: sends fluid to the needle  (the port pointing at the instrument's body)|
| `K>`         | `30` | `b` | Runs pump in forward direction.|			
| `K<`         | `30` | `b` | Runs pump in reverse direction.|
| `KH`         | `30` | `b` | Stops pump.|			
		