The display wall is part of an extended desktop seen by the VizLab computer. That means that any window you open on the VizLab computer can be dragged onto the display wall and viewed there.

For convenience there is a hotkey combination - `Win+F11` - which will maximize the active window to fill the entire display wall.

# Technical Details

The `Win+F11` hotkey combination which maximizes the current window to fill the full display is provided via the "[Dual Monitor Tools](http://dualmonitortool.sourceforge.net/)" (<img src="https://github.com/abensonca/CarnegieVizLab/wiki/dual_96_48.png" alt="DMT logo" width="32"/>) software. Under the Swap Screen -> User Defined Areas section the first user defined area has been configured to correspond to the full display wall. It is named "VizWall", starts at position `0x2160` (the top edge of the wall), and has size `9600x7560` which spans the entire wall.

Other user defined areas could be configured to correspond to other regions of the wall (e.g. the middle few rows).