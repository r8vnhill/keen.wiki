The _Fundamental Theorem of Arithmetic_ states that every integer greater than 1 is either a **prime
number** or can be represented as a **unique product** of prime numbers. 
This is also known as the **prime factorization** of an integer.
For example, the prime factorization of 15 is 3 x 5.

In this example we will use a genetic algorithm to find the prime factorization of a given integer.

# Fitness Function

We will define the fitness function as the absolute difference between the product of the prime 
factors and the given integer.
We can achieve this in the following way:

```kotlin
fun absDiff(genotype: Genotype<Int>) =
    genotype.flatten()
        .map { it.toLong() }
        .let { factors -> abs(TARGET.toLong() - factors.fold(1L) { acc, i -> acc * i }) }
        .toDouble()
```

There are a few things to note here:
- We use the ``map`` function to convert the genotype to a list of 64-bit integers.
  This is necessary because we will be multiplying the factors together, and the result may overflow
  the 32-bit integer range.
- We use the ``fold`` function to multiply the factors together.
  This is a more compact way of multiplying a list of numbers together.
- We use the ``abs`` function to get the absolute value of the difference.
  This is necessary because we want to minimize the fitness function, and the absolute value of a
  negative number is the same as the positive number.

# Setup

The next step is initializing the engine.

For the genotype of the individuals, we will be using an ``IntChromosome``, which is a chromosome
that contains genes of type ``Int``.
For this problem we will define the range of the values as [1, 200].
But since we are only interested in the prime factors, we will use a ``filter`` to only allow values
that are prime numbers.

We can do this as follows:

```kotlin
ints { 
    size = 10
    range = 1 to 200
    filter = { it in candidateFactors } 
}
```

where ``candidateFactors`` is a list of 1 and the prime numbers from 2 to 200.

The engine can then be created as follows:

```kotlin
val engine = engine(::absDiff, genotype {
  chromosome {
      ints {
          size = 10
          range = 1 to 200
          filter = { it in candidateFactors }
      }
  }
}) {
    populationSize = 5000
    alterers = listOf(Mutator(0.3), SinglePointCrossover(0.3))
    optimizer = FitnessMinimizer()
    limits = listOf(SteadyGenerations(10), GenerationCount(1000))
    statistics = listOf(StatisticCollector(), StatisticPlotter())
}
```

Here we are creating a population of 10,000 individuals, and we are using a ``SinglePointCrossover``
with a probability of 0.3 and a ``Mutator`` with a probability of 0.3.
We are also using a ``FitnessMinimizer`` to minimize the fitness function, and we are stopping the
engine when the fitness is 0.0 or after 1,000 generations.

# Results

The engine can then be run as follows:

```kotlin
val result = engine.run()
```

We can run the engine and print the result as follows:

```kotlin
val result = engine.run()
println(engine.statistics.first())
println(buildString {
    append("$TARGET = ")
    append(result.best?.genotype?.flatten()?.filter { it > 1 }
        ?.joinToString(" * "))
})
```

The output of the program is as follows:

```
------------ Statistics Collector -------------
-------------- Selection Times ----------------
|--> Offspring Selection
|   |--> Average: 1.6 ms
|   |--> Max: 14 ms
|   |--> Min: 0 ms
|--> Survivor Selection
|   |--> Average: 1.4 ms
|   |--> Max: 14 ms
|   |--> Min: 0 ms
--------------- Alteration Times --------------
|--> Average: 7.771428571428571 ms
|--> Max: 55 ms
|--> Min: 3 ms
-------------- Evolution Results --------------
|--> Total time: 4632 ms
|--> Average generation time: 132.28571428571428 ms
|--> Max generation time: 1383 ms
|--> Min generation time: 74 ms
|--> Generation: 34
|--> Steady generations: 10
|--> Fittest: {  [ [3, 1, 1, 2, 2, 7, 5, 1, 1, 1] ]  -> 0.0 }
|--> Best fitness: 0.0
420 = 3 * 2 * 2 * 7 * 5
```

As you can see, the engine found the prime factors of 420 in 34 generations.
This is a pretty good result, now let's see the evolution of fitness over time.

![Mutator Evolution fitness](prime_factorization_fitness_1.png)

Hold it! Why are the worst and average not decreasing?

This is actually pretty common to see in genetic algorithms, and is one of the reasons why we 
provide the ``StatisticPlotter`` class.

The reason why the worst and average fitness are not decreasing is because the operators we are
using are not suited for this problem.
In particular, the ``Mutator`` causes each generation to be "unstable" since it is very easy to lose
the optimum solution when changing an integer on a multiplication to another random one.
Let's consider the following case, we are looking for the prime factors of 12 (which are 2, 2 
and 3) and the best individual of the current generation is ``2 * 3 * 3`` which has a fitness of 6.
Now, let's assume a very bad case where the ``Mutator`` changes the first 3 to 127, generating a new
individual with a fitness of 750, this is a huge increase in fitness.

This is why we need to use a different operator, and the ``SwapMutator`` is a good candidate.
The ``Mutator`` takes a random gene on a chromosome and changes it to a random value, the 
``SwapMutator`` on the other hand selects two random genes on a chromosome and swaps their 
positions.
This operator may not do much by itself, but it can be used in combination with other operators to
improve the performance of the algorithm.

```kotlin
// Change this
alterers = listOf(Mutator(0.3), SinglePointCrossover(0.3))
// To this
alterers = listOf(SwapMutator(0.3), SinglePointCrossover(0.3))
```

Let's see how the evolution of fitness looks like when using the ``SwapMutator``:

![SwapMutator Evolution fitness](prime_factorization_fitness_2.png)

**[Full code](https://github.com/r8vnhill/keen/blob/master/src/main/kotlin/cl/ravenhill/keen/examples/PrimeFactorization.kt)**

# What's next?

[Single Variable Function Optimization](Single-Variable-Function-Optimization.md)

# References

- Bergel, Alexandre. Agile Artificial Intelligence in Pharo: Implementing Neural Networks, Genetic 
  Algorithms, and Neuroevolution. For Professionals by Professionals. New York: Apress, 2020.
