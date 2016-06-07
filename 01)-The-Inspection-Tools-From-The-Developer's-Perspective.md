# The Inspection Tools From The Developer's Perspective

![ConceptDiagramm](http://heretic-byte.com/gitHubWiki/ConceptDiagramm----Developer-And-Testing-Tools.jpg)
_(You may zoom into this image to see the details)_

# Information Inspection In General

I consider an information only to be valuable, when it is seen in the relation to the totality it belongs to. 

Let me give you a quick example: 

_The information of the gain of a stock is worthless without further informations. How much was the initial price of a stock at the beginning of its emission? What was its quotation the last quarter, this quarter, the last month, week, day, hour? And how is the rest of the local and global stock market developing?_ 

_Conclusively the live ticker, showing the actual stock values, can be considered to be absolutely wortheless. A pseudo information pretending the tv-station makes a journalistic contribution._

But what does this tell us about debugging and code inspection?

The software code must be seen as a whole. So, debugging, benchmarking, unit-tests, code-coverage-reports and integrity tests belong to the same family and should be applied complementing each other.

## Debugging Tools

In HAXE (like in many other languages as well) every code expression can be tracked. Each expression type will leave a characteristic mark (called _landmark_). Each time a variable is declared, initialized or changes its value, a specific mark will be left as well (called _redSpot_).


