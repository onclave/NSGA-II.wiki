# Welcome to NSGA-II v3 Documentation.

## The NSGA2 class

`com.debacharya.nsgaii.NSGA2`

> An instance of this class is used to run the NSGA-II algorithm. This class defines the core algorithm of NSGA-II. Calling the `run()` method on an instance of `NSGA2` gets the algorithm running. It requires an instance of `Configuration` class to run, which describes all the configuration required for that run. The `Configuration` class is described later in the documentation.

Constructors
---

`NSGA2` has two constructors:

* `NSGA2()`: creates an instance of `NSGA2` with a default configuration object that provides a default implementation of every plugin needed by the algorithm to run. While this constructor is not of much use to the user, but this helps run a proof-of-concept for the algorithm itself with all the default plugins filled in. To run the PoC, the user can simply run

```java
(new NSGA2()).run();
```

* `NSGA2(Configuration)`: creates an instance of `NSGA2` by taking a configuration object as parameter. This will be usually the most useful constructor for `NSGA2` for the user. The user can configure his / her plugins to the liking and then pass it to the `NSGA2` constructor for the algorithm to be setup according to the users needs.

Methods
---

* `run()`: Runs the actual NSGA-II core algorithm. It returns the Pareto Front or the last child as a `Population` object. This needs to be called on an instance of `NSGA2` to run the actual algorithm.

* `preparePopulation(Population)`: This method takes a `Population` object and basically performs all the operations needed to be performed on the parent population in each generation. It executes the following operations on the population instance in order.
    * It calculates the objective values of all the chromosomes in the population based on the objective functions set in the `Configuration` instance.
    * It then runs fast non-dominated sort on the population as defined in `NSGA-II paper [DOI: 10.1109/4235.996017] Section III Part A.`
    * It then assigns crowding distance to each chromosome.
    * Finally, it sorts the chromosomes in the population based on its assigned rank.

* `getChildFromCombinedPopulation`: This method takes a `Population` of size `2N` (_a combination of parent and child, both of size `N`, according to the originally proposed algorithm_) and returns a new `Population` instance of size `N` by selecting the first `N` chromosomes from the combined population, based on their rank. If it has to choose `M` chromosomes of rank `N` such that `M > N`, it then sorts the `M` chromosomes based on their crowding distance.

* `fastNonDominatedSort`: This is an implementation of the fast non-dominated sorting algorithm as defined in the NSGA-II paper [DOI: 10.1109/4235.996017] Section III Part A. It takes as a parameter, the population object that needs to undergo fast non-dominated sorting algorithm.

**in progress**
