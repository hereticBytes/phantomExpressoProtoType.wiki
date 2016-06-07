# Code Testing

![Code-Testing Block](http://heretic-byte.com/gitHubWiki/Code-Testing.jpg)

## Unit-Testing

The unit-testing libraries I know have some short-comings in their handling. Though they seem to be very easy to use, they turn out to be very complicated at the second look. 

One problem is to enter each branch of a method _(e.g. if-scope)_ If they are neglected, parts of the code remain untested. So, a tool needs to be developed to help the testing person to find into each specific branch of a tested function. Maybe each branch even will be addressed individuallly.

## Code-Coverage-Report

A fundamental part of unit-tests is the code-coverage-report. The goal is that the unit-tests cover 100%. Although this is an ambitious target for many unit-testing-units, this should not only be seen as a _"theoretical ideal"_. Having an exhaustive coverage is the only way to grant the reliability and quality of software code.

## Sample Testing

Sample Testing infuses custimized code to visualize intermediate results of complex procedures.
When I am programming code for 3D Studio Max it very often deals with vectors. In many cases, creating a vector is only one of many steps. The chain of possible mistakes is very long. And each vector is a very abstract information. 

So, it would be very helpful having a visual test, if each step and each vector is calculated as expected. This could be easily achieved by infusing a function, that the developer can produce on his own. It is placed by him easily by following simple rules how to locate the code infusion. Although he will be handling a macro then, he does not need to know anything about macro programming.

