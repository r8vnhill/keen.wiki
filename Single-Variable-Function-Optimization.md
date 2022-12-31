Now we will try to solve a typical use case of evolutionary algorithms: function optimization.
For this example, we will try to find the minimum of the function:

![f(x) = ln(cos(sin(x)) + sin(cos(x)))](equation.png)

If we plot this function from -2π to 2π, we get the following graph:

<img height="300" src="function_opt.png" width="300" alt="Real function plot"/>

Minimizing this function is not trivial, and it is a good example of a problem that can be solved 
using evolutionary algorithms.

# Fitness Function

The fitness function is very simple, it receives an individual and returns the value of the function
for that individual.

```kotlin
private fun fitnessFunction(genotype: Genotype<Double>) = genotype.flatten().first()
    .let {
        ln(cos(sin(it)) + sin(cos(it)))
    }
```

There are two things to notice here:

- The genotype contains a list of chromosomes, and each chromosome contains a list of genes. 
  This makes it difficult to access the value of the gene, so we use the `flatten()` function to
  get a list with only the values (``dna``) of the genes.
- The fitness function is a function of a single variable, so we only need the first gene of the
  flattened genotype.

# Engine setup

The next step is initializing the engine.

For the genotype of the individuals, we will be using a ``DoubleChromosome``, which is a chromosome
that contains genes of type ``Double``, with a minimum value of -2π and a maximum value of 2π.
This can be done as follows:

```kotlin
doubles { size = 1; range = (-2.0 * Math.PI) to (2 * Math.PI) }
```

Since we are optimizing a single variable function, we only need one gene in the chromosome (i.e.
``size = 1``).

The engine can then be created as follows:

```kotlin
val engine = engine(::fitnessFunction, genotype {
    chromosome { doubles { size = 1; range = (-2.0 * Math.PI) to (2 * Math.PI) } }
}) {
    populationSize = 50
    optimizer = FitnessMinimizer()
    alterers = listOf(Mutator(0.1), MeanCrossover(0.15))
    limits = listOf(SteadyGenerations(20))
    statistics = listOf(StatisticCollector(), StatisticPlotter())
}
```

Here:
- We are creating a population of 50 individuals.
- We are using a ``FitnessMinimizer``, which means that the engine will try to minimize the fitness
  function (since we are trying to find the minimum of the function).
- We are using a ``Mutator`` and a ``MeanCrossover`` as the alterers. The ``Mutator`` will mutate
  the genes of the individuals, and the ``MeanCrossover`` will combine the genes of the parents by 
  taking the mean of the genes' values.
- We are using a ``SteadyGenerations`` limit, which means that the engine will stop if the fitness 
  of the best individual in the population does not change for 20 generations.
- We are using a ``StatisticCollector``, which will make a summary of the evolution process.
- We are using a ``StatisticPlotter``, which will plot the evolution process.

# Collecting the results

Now we can run the engine and obtain the results:

```kotlin
engine.run()
println(engine.statistics.first())
```

This will output something like this:

```
------------ Statistics Collector -------------
-------------- Selection Times ----------------
|--> Offspring Selection
|   |--> Average: 0.4772727272727273 ms
|   |--> Max: 9 ms
|   |--> Min: 0 ms
|--> Survivor Selection
|   |--> Average: 0.45454545454545453 ms
|   |--> Max: 8 ms
|   |--> Min: 0 ms
--------------- Alteration Times --------------
|--> Average: 0.7954545454545454 ms
|--> Max: 15 ms
|--> Min: 0 ms
-------------- Evolution Results --------------
|--> Total time: 160 ms
|--> Average generation time: 3.522727272727273 ms
|--> Max generation time: 90 ms
|--> Min generation time: 0 ms
|--> Generation: 43
|--> Steady generations: 20
|--> Fittest: {  [ [-2.448864730261203] ]  -> -2.2337407470541244 }
|--> Best fitness: -2.2337407470541244
```

Let's focus on the ``Fittest`` parameter, which contains the best individual found by the engine.
It is defined as a pair (``-2.443953721458281``, ``-2.2336568543940163``) where the first value is
the genotype of the best individual, and the second value is its fitness.
This means that the solution found is that the minimum of the function is ``-2.2336568543940163`` 
and it is achieved when ``x = -2.443953721458281``, you can check this result by using a tool like
[Wolfram Alpha](https://www.wolframalpha.com/input?i=minimize+ln%28cos%28sin%28x%29%29+%2B+sin%28cos%28x%29%29%29).

As you can see, the engine was able to find the minimum of the function in 43 generations, which is
a very good result.
You can see the evolution process in the following graph:
![Evolution process](single_variable_opt_fitness.png)

**[Full code](https://github.com/r8vnhill/keen/blob/master/src/main/kotlin/cl/ravenhill/keen/examples/optimization/RealFunction.kt)**