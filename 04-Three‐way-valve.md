The three-way valve attached to the instrument is a NResearch [225T031](https://www.nresearch.com/Images/Valves/PDF/225T031.pdf) valve.

# Purpose
The Gilson 223 comes with a three-way diverting valve attached to the sampler arm. The inlet to this valve is on the top of the valve (as mounted on the instrument). The fluid can come out of either side of the valve. The purpose is multifold:


* Stop sample from dispensing into vials as the needle passes over them. 
  * If the valve is not used, liquid is constantly coming out of the sample needle. As the needle passes over the rack of vials, liquid may end up in unwanted places, causing sample contamination or safety issues.
* Allow recirculating experiments. While valve is set to not dispense to the needle, the fluid can be recirculated back to the reactor.

# Operation

To operate the diverting valve, you must use a `GSIOC` task in your method. GSIOC is Gilson's proprietary language for communicating with the instruments. 

The GSIOC task can be found at `Auxiliary/GSIOC`. Select the Liquid Handler instrument (or use a `GSIOC with ID` command, with `ID = 10`).

|GSIOC |Command & Description |
|---|---|
|`V0`|Sends fluid to recirculation/waste (the port pointing away from the instrument's body)|
|`V1`| Sends fluid to the needle  (the port pointing at the instrument's body) |

_Note: There is a `Task` (found under `Auxiliary/Valve Off`) which appears to be the correct choice for operating the valve. *This is a trap!* For whatever reason, this `Task` does not work. Do not use this command to operate the valve. A bit frustrating._

# Ports/Connectors
The ports of the valve take 1/4"/28 connectors. We have a variety of hose barbs, but they can also be used with PEEK connectors if you want to use a very thin tube. If you need to purchase connectors, industrial suppliers like McMaster carry them.