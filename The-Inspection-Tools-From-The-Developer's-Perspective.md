# The Inspection Tools From The Developer's Perspective

![ConceptDiagramm](http://heretic-byte.com/gitHubWiki/ConceptDiagramm----Developer-And-Testing-Tools.jpg)
_(You may zoom into this image to see the details)_

# Information Inspection In General

I consider an information only to be valuable, when it is seen in the relation to the totality it belongs to. 

For example: _The information of the gain of a stock is worthless without further informations. How much was the initial price of a stock at the beginning of its emission? What was its quotation the last quarter, this quarter, the last month, week, day, hour? And how is the rest of the local and global stock market developing? 

Conclusively the live ticker, showing the actual stock values, can be considered not only to be absolutely wortheless. Much worse: it is a pseudo-information suggesting you to have the total controle over your investment._

But what does this tell us about debugging and code inspection?

The software code must be seen as a whole. So, debugging, benchmarking, unit-tests, code-coverage-reports and integrity tests belong to the same family and should be applied complementing each other.

## Debugging Tools

In HAXE (like in many other languages as well) every code expression can be tracked. Each expression type will leave a characteristic mark (called _landmark_). Each time a variable is declared, initialized or changes its value, a specific mark will be left as well (called _redSpot_).

### BlackThread

The BlackThread is the code recognition on compile time. So, a compiler can be developed that works like any "classic" compiler. It is suitable for a quick debugging approach.

### BlueThread

The BlueThread collects all characteristic expression types (ExprDef) and variable expressions as _landmarks_ and _redSpots_ on runtime. Of cause, it stores their position, as well.

Out of this bunch of informations other inspection methods can be distilled.

But the BlueThread may be used for debugging as well. So it can be used to identify the critical code of C++ Nullpointer exception. Therefore (and for other purposes as well) the collector of landmarks and redSpots should be outsourced to a stand-alone software or a debugging server. So, the code that is supposed to be debugged, may crash while the collected data persists in the inspector. 

### RedThread

If the processing of a variable is supposed to be ovserved (like in "classic" debugging) the redDots belonging to this specific variable are filtered and given out with the landmarks and positions belonging to them.

### RedThread With BackTracking

This feature tracks back all variables that have an influence on the observed variable. So, it is possible to see _"where the variable came from"_. This complements the question _"where the variable is going to"_.

