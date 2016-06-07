# The Code Inspector Tools In Particular

### A concept draft

In HAXE (like in many other languages as well) every code expression can be tracked. Each expression type will leave a characteristic mark (in this concept called _landmark_). Each time a variable is declared, initialized or changes its value, a specific mark will be left as well (called _redSpot_).

## Debugging

![Debugging_Block](heretic-byte.com/gitHubWiki/Debugging_Block.jpg)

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

## Code Evaluation/ Structure Reconnaissance

### YellowWeb

The YellowWeb is the representation of the class structure of the sofware code. Any reference between types are depicted. So, a further development could implement a generator of e.g a UML Class Diagram.

### OrangeThread

The OrangeThread detects the defacto usage of function at runtime. The OrangeThread could be used for **benchmarking**. It also could be used to analyse the behaviour test-users. How are specific functions used? What usecases are accepted? What workflows are preferred? This could be logged in a permanent statistic.

Also combined with the code-coverage-report, it can tell, how many times a function of a library was used. Is the library used anyway? Is it important or could it be substituted?