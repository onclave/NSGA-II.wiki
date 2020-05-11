## Welcome to NSGA-II v3 Documentation.

### The NSGA2 class

`com.debacharya.nsgaii.NSGA2`

> An instance of this class is used to run the NSGA-II algorithm. This class defines the core algorithm of NSGA-II. Calling the `run()` method on an instance of `NSGA2` gets the algorithm running. It requires an instance of `Configuration` class to run, which describes all the configuration required for that run. The `Configuration` class is described later in the documentation.

`NSGA2` has two constructors:

* `NSGA2()`: creates an instance of `NSGA2` with a default configuration object that provides a default implementation of every plugin needed by the algorithm to run.

**in progress**
