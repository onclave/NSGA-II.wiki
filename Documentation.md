## Welcome to NSGA-II v3 Documentation.

Since NSGA-II is more like a set of protocols to follow as an algorithm rather than a concrete implementation of every aspect, this package has been re-written from scratch keeping complete customizability in mind. Apart from the core concepts of the algorithm, everything is considered to be a plugin external to the algorithm that can be implemented by the user and dynamically plugged into the algorithm during runtime as needed. This opens up the possibility of the package to be used simply as a PoC or be converted into something much more complex according to the users needs.

### The NSGA2 class

`com.debacharya.nsgaii.NSGA2`

> An instance of this class is used to run the NSGA-II algorithm. This class defines the core algorithm of NSGA-II. Calling the `run()` method on an instance of `NSGA2` gets the algorithm running. It requires an instance of `Configuration` class to run, which describes all the configuration required for that run. The `Configuration` class is described later in the documentation.

`NSGA2` has two constructors:

* `NSGA2()`: creates an instance of `NSGA2` with a default configuration object that provides a default implementation of every plugin needed by the algorithm to run.
