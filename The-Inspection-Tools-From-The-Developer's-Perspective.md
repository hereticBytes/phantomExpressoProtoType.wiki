# The Inspection Tools From The Developer's Perspective

![ConceptDiagramm](http://heretic-byte.com/gitHubWiki/ConceptDiagramm----Developer-And-Testing-Tools.jpg)
_(You may zoom into this image to see the details)_

In HAXE (like in many other languages as well) every code expression can be tracked. Each expression type will leave a characteristic mark (called _landmark_). Each time a variable is declared, initialized or changes its value, a specific mark will be left as well (called _redSpot_).

## BlackThread

The BlackThread is the code recognition on compile time. So, a compiler can be developed that works like any "classic" compiler. It is suitable for a quick debugging approach.

## BlueThread

The BlueThread collects all characteristic expression types (ExprDef) and variable expressions as _landmarks_ and _redSpots_ on runtime.

Out of this bunch of informations other inspection methods can be distilled.

But the BlueThread may be used for debugging as well. So it can be used to identify the critical code of C++ Nullpointer exception. Therefore (and for other purposes as well) the collector of landmarks and redSpots should be outsourced to a stand-alone software or a debugging server. So, the code that is supposed to be debugged, may crash while the collected data persists in the inspector. 



