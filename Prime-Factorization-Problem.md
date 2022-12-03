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
IntChromosome.Factory(10, 1..200) { it in candidateFactors }
```

where ``candidateFactors`` is a list of 1 and the prime numbers from 2 to 200.

The engine can then be created as follows:

```kotlin
val engine = engine(::absDiff, genotype {
    chromosomes = listOf(IntChromosome.Factory(10, 1..200) { it in candidateFactors })
}) {
    populationSize = 10000
    alterers = listOf(SinglePointCrossover(0.3), Mutator(0.3))
    optimizer = FitnessMinimizer()
    limits = listOf(TargetFitness(0.0), GenerationCount(1000))
    statistics = listOf(StatisticCollector())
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
|   |--> Average: 9.526315789473685 ms
|   |--> Max: 79 ms
|   |--> Min: 3 ms
|--> Survivor Selection
|   |--> Average: 7.105263157894737 ms
|   |--> Max: 62 ms
|   |--> Min: 2 ms
--------------- Alteration Times --------------
|--> Average: 283.63157894736844 ms
|--> Max: 499 ms
|--> Min: 196 ms
-------------- Evolution Results --------------
|--> Total time: 24950 ms
|--> Average generation time: 1312.7368421052631 ms
|--> Max generation time: 5189 ms
|--> Min generation time: 874 ms
|--> Generation: 19
|--> Steady generations: 0
|--> Fittest: {  [ [1, 1, 1, 5, 1, 2, 2, 3, 1, 7] ]  -> 0.0 }
|--> Best fitness: 0.0
420 = 5 * 2 * 2 * 3 * 7
```

As you can see, the engine found the prime factors of 420 in 19 generations.

**[Full code](https://github.com/r8vnhill/keen/blob/master/src/main/kotlin/cl/ravenhill/keen/examples/PrimeFactorization.kt)**
# References

- Bergel, Alexandre. Agile Artificial Intelligence in Pharo: Implementing Neural Networks, Genetic 
  Algorithms, and Neuroevolution. For Professionals by Professionals. New York: Apress, 2020.
