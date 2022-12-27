The _One Max_ problem is a well known problem widely used to exemplify the genetic algorithms'
capabilities.
The problem consists of maximizing the number of ones in a bit string.
The following example shows how to solve the _One Max_ problem with _Keen_.

# Setting up

To solve the problem, we will be using the evolution ``Engine``; this is the central entity of the
library.

## Fitness function

The fitness function is a function that receives a ``Genotype`` (the genetic material of an 
individual), and returns a ``Double`` value (the fitness of the genotype).

The fitness function is defined as follows:

```kotlin
fun count(genotype: Genotype<Boolean>) = 
    genotype.flatten().count { it }.toDouble()
```

This function simply counts the number of ``true`` values in the genotype and returns it as a
``Double`` value.
A few things to note here:

- The ``flatten`` function is used to convert the genotype into a one-dimensional list with the 
  underlying values that compose the genotype. In this case, this will be a list of ``Boolean``
  values.
- The ``count`` function receives a predicate function that receives an input (automatically called
  ``it``) and returns a ``Boolean`` value, and then returns the number of elements in the list that
  satisfy the predicate.
  In this case, the predicate function simply checks if the input is ``true``.

## Evolution engine

Now, let's create a ``main`` function and define the engine.
The ``Engine`` is responsible for the evolution process, and it is configured by the
``engine`` function.
The ``engine`` function receives a fitness function and a configuration block.
  We can define a reference to the fitness function using the ``::`` operator, which is called the
"function reference" operator.

```kotlin
fun main() {
    val engine = engine(::count, /*...*/) {
        // We will fill this block later      
    }
}
```

Great!
Next, we need to define the genotype.
The genotype is a collection of information that encodes a possible solution to the problem.
A genotype is composed of chromosomes, and each chromosome is composed of genes.
To define a genotype, we use the ``genotype`` function, which receives a _configuration block_.

```kotlin
val engine = engine(::count, genotype {
    chromosome { booleans { size = 20; truesProbability = 0.15 } }
}) {
    // We will fill this block later          
}
```

Here, we defined a new ``Genotype`` composed of boolean chromosomes, each with 20 genes, and a
trues-to-false ratio of 15% (i.e., 15% of the genes are true, and 85% are false).

Now we need to define the population size, which is the number of individuals in the population.
The population size is defined by the ``populationSize`` property.

```kotlin
val engine = engine(::count, genotype {
    chromosome { booleans { size = 20; truesProbability = 0.15 } }
}) {
    populationSize = 500
}
```

Since the problem is relatively simple, we can use a small population size.

Next, we can define the algorithm that will select the offspring and the survivors.
Here we use a Tournament Selection, which is a selection algorithm that creates a "Tournament" of
random individuals and selects the best one of the participants.
If no ``selector`` is specified, a Tournament Selection with 3 participants is used by default,
generally more than 3 participants is not necessary, and it can even be detrimental to the evolution
process.
In this example we will use a Tournament Selection with 2 participants since the problem to solve is
very simple.

```kotlin
val engine = engine(::count, genotype {
    chromosome { booleans { size = 20; truesProbability = 0.15 } }
}) {
    populationSize = 500
    selector = TournamentSelector(2)
}
```

The next step is to define the alterers, which are the strategies used to alter the population in
each generation, this is a very important step in the evolution process since it is responsible for
the genetic diversity of the population (otherwise the population is likely to converge to a local
optimum instead of the actual solution of the problem).

The alterers are defined by the ``alterers`` property.

```kotlin
val engine = engine(::count, genotype { /* ... */ }) {
    /* ... */
    alterers = listOf(Mutator(0.55), SinglePointCrossover(0.06))
}
```

Here, we defined two alterers: a ``Mutator`` and a ``SinglePointCrossover``.
The ``Mutator`` is a simple alterer that changes the value of a gene with a given probability to 
another random value.
The ``SinglePointCrossover`` is an alterer that receives two parents and returns two children by
selecting a random point in the genotype and swapping the genes after that point.

Lastly, we need to tell the engine under which conditions the evolution process should stop.
This is done by the ``limits`` property.

```kotlin
val engine = engine(::count, genotype { /* ... */ }) {
    /* ... */
    limits = listOf(GenerationCount(100), TargetFitness(20.0))
}
```

Here, we defined two limits: a ``TargetFitness`` limit, which stops the evolution process when
the fitness of the population reaches a certain value, and a ``GenerationCount`` limit,
which stops the evolution process after 100 generations.
The evolution process will stop when any of the limits is reached.

# Running the engine

Now that we have defined the engine, we can run it, we will call this "evolution".

The evolution works as follows:

```kotlin
// Not the actual implementation!
fun evolve() {
    createPopulation()
    while (limits.none { it(this) }) { // While none of the limits are met
        population = select(populationSize)     // Select the population
        population = alter(population)          // Alter the population
    }
}
```

This allows us to easily perform the evolution process by just calling:

```kotlin
engine.run()
```

# Collecting the results

_Keen_ provides a variety of "collectors" for the statistics of the evolution process, which can be 
used to get a summary of the results of the evolution.
We can add a collector to the engine by using the ``statistics`` property.

```kotlin
val engine = engine(::count, genotype { /* ... */ }) {
    /* ... */
    statistics = listOf(StatisticCollector(), StatisticPlotter())
}
```

And then we can get the statistics by simply calling:

```kotlin
engine.statistics.first()
```

This will print a result similar to the following:

```text
------------ Statistics Collector -------------
-------------- Selection Times ----------------
|--> Offspring Selection
|   |--> Average: 1.3636363636363635 ms
|   |--> Max: 17 ms
|   |--> Min: 0 ms
|--> Survivor Selection
|   |--> Average: 1.0 ms
|   |--> Max: 11 ms
|   |--> Min: 0 ms
--------------- Alteration Times --------------
|--> Average: 4.863636363636363 ms
|--> Max: 53 ms
|--> Min: 0 ms
-------------- Evolution Results --------------
|--> Total time: 1963 ms
|--> Average generation time: 87.18181818181819 ms
|--> Max generation time: 786 ms
|--> Min generation time: 16 ms
|--> Generation: 21
|--> Steady generations: 0
|--> Fittest: {  [ 1111|1111|1111|1111|1111 ]  -> 20.0 }
|--> Best fitness: 20.0
```

We also added a ``StatisticPlotter``, which will plot the evolution of the best fitness of the
population in each generation.
The plotter will open a browser window with the plot.

![Evolution fitness](one_max_fitness.png)

# Conclusion

In this tutorial we learned how to use _Keen_ to solve the OneMax problem.
We learned how to define the problem, the genotype, the population size, the selection algorithm,
the alterers, and the limits.
We also learned how to run the evolution process and how to collect the results.

# Next steps

In the next tutorial we will learn how to use _Keen_ to solve the Guessing Word problem.

[Next: Guessing Word](Word-Guessing-Problem)

## Full code

```kotlin
package cl.ravenhill.keen.examples.ga.basics

import cl.ravenhill.keen.Builders.Chromosomes.booleans
import cl.ravenhill.keen.Builders.engine
import cl.ravenhill.keen.Builders.genotype
import cl.ravenhill.keen.genetic.Genotype
import cl.ravenhill.keen.limits.GenerationCount
import cl.ravenhill.keen.limits.TargetFitness
import cl.ravenhill.keen.operators.crossover.SinglePointCrossover
import cl.ravenhill.keen.operators.mutator.Mutator
import cl.ravenhill.keen.operators.selector.TournamentSelector
import cl.ravenhill.keen.util.statistics.StatisticCollector
import cl.ravenhill.keen.util.statistics.StatisticPlotter


fun count(genotype: Genotype<Boolean>) = genotype.flatten().count { it }.toDouble()

fun main() {
  val engine = engine(::count, genotype {
    chromosome { booleans { size = 20; truesProbability = 0.15 } }
  }) {
    populationSize = 500
    selector = TournamentSelector(sampleSize = 2)
    alterers = listOf(Mutator(probability = 0.55), SinglePointCrossover(probability = 0.2))
    limits = listOf(GenerationCount(100), TargetFitness(20.0))
    statistics = listOf(StatisticCollector(), StatisticPlotter())
  }
  engine.run()
  println(engine.statistics.first())
  (engine.statistics.last() as StatisticPlotter).displayFitness()
}
```

## What's next?

[Guessing Word](Word-Guessing-Problem.md)

# References

- “One Max Problem — DEAP 1.3.3 Documentation.” Accessed December 1, 2022. 
  https://deap.readthedocs.io/en/master/examples/ga_onemax.html.
