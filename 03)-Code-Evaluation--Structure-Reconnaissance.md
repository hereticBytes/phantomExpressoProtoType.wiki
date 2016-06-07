## Code Evaluation/ Structure Reconnaissance

![Evaluation Block](http://heretic-byte.com/gitHubWiki/Code_Evaluation_Block.jpg)

### YellowWeb

The YellowWeb is the representation of the class structure of the sofware code. Any reference between types are depicted. So, a further development could implement a generator of e.g a UML Class Diagram.

### OrangeThread

The OrangeThread detects the defacto usage of function at runtime. The OrangeThread could be used for _**benchmarking**_. It also could be used to analyse the behaviour test-users. How are specific functions used? What usecases are accepted? What workflows are preferred? This could be logged in a permanent statistic.

Also combined with the code-coverage-report, it can tell, how many times a function of a library was used. Is the library used anyway? Is it important or could it be substituted?