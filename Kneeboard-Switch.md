[back to Developing Profiles](https://github.com/BlueFinBima/Helios/wiki/developing-Profiles)



![](https://i.imgur.com/6R0cMqr.png)

This rockers Switch let you control the flow of a [KneeBoard](https://github.com/BlueFinBima/Helios/wiki/Kneeboard).

The output binding of the kneeboard "position changed" need to be conected to the input binging "set Kneeboard position" on the switch, and the output binding of the switch "Kneeboard position changed" need to be conected to the input binging "set position" on the Kneeboard

Input Bindings:
- toggle hidden
- set hidden
- set indicator
- set position
- set Kneeboard position = current position of the Kneeboard

Output bindings:
- released
- position changed
- Kneeboard position changed = current position of the Kneeboard




