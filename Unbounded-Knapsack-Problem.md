The _Knapsack Problem_ is a well known **combinatorial optimization** problem. 
It consists of finding the best combination of items to put in a knapsack, given a set of items with
their respective weights and values. 
The goal is to maximize the total value of the items in the knapsack, while keeping the total weight
of the items in the knapsack below the knapsack's capacity.

In this example, we'll be showing how to extend _Keen_ to solve the Knapsack Problem.

# Setup

The first step is to define the items that we want to put in the knapsack.
For this we can use the native ``Pair<T, U>`` class, where ``T`` is the weight of the item and ``U``
is the value of the item.

```kotlin
private const val MAX_WEIGHT = 15

private val items = listOf(4 to 12, 2 to 1, 2 to 2, 1 to 1, 10 to 4, 0 to 0)
```

Next we need to define our own structures to model the problem by extending the ``Gene`` and 
``Chromosome`` interfaces.
This will be very useful since it will allow us to model almost any problem we want to solve.

Let's start with the ``KnapsackGene`` class, which will represent a single item in the knapsack.
It will be a ``Gene`` of type ``Pair<Int, Int>``.

There are two method we need to implement here:

- ``generator()``: This method will be called when the gene needs to be mutated. 
  In this case, we'll just return a random item from the ``items`` list.
- ``duplicate(dna)``: This is the method that will create new genes by duplicating the given ``dna``.
  In this case, we'll just return a new gene with the same item as the given ``dna``.
- 
```kotlin
class KnapsackGene(override val dna: Pair<Int, Int>) : Gene<Pair<Int, Int>> {
  override fun generator() = items.random(random)

  override fun duplicate(dna: Pair<Int, Int>) = KnapsackGene(dna)

  override fun toString() = "(${dna.first}, ${dna.second})"
}
```

There are a few things to note here:

- The ``Core.random`` variable is a ``Random`` instance that is provided by the ``Core`` object, 
  which is an object that has variables and functions that are accessible from anywhere in the code.
  It is used to generate random numbers and by default is seeded with the current time in 
  milliseconds.
- The ``toString()`` method is used to print the gene in a more readable way.

Next we need to define the ``KnapsackChromosome`` class, which will represent the knapsack itself.
It will be a ``Chromosome`` of type ``Pair<Int, Int>``.

There's only two things we need to worry to implement a ``Chromosome``, that being the 
``duplicate(genes)`` method, and the ``Factory`` class.

The ``duplicate`` method will be called when the chromosome needs to be duplicated from a list of
genes.
In this case, we'll just return a new chromosome with the given genes.

The ``Factory`` class is used to create new chromosomes.
It implements the ``Chromosome.Factory`` interface, which has a single method, ``make()``.
This method will be called when a new chromosome needs to be created.

Additionally, we'll also override the ``verify()`` method that will check if the knapsack exceeds
the maximum weight.
If it does, the chromosome will be marked as invalid and will be penalized accordingly.

```kotlin
class KnapsackChromosome(override val genes: List<KnapsackGene>) :
        Chromosome<Pair<Int, Int>> {
  override fun duplicate(genes: List<Gene<Pair<Int, Int>>>) =
    KnapsackChromosome(genes.map { KnapsackGene((it.dna)) })

  override fun verify() = genes.sumOf { it.dna.second } <= MAX_WEIGHT

  override fun toString() = genes.joinToString(", ", "[", "]")

  class Factory(private val size: Int, private val geneFactory: () -> KnapsackGene) :
          Chromosome.Factory<Pair<Int, Int>> {
    override fun make() = KnapsackChromosome((0 until size).map { geneFactory() })
  }
}
```

Now we can create our engine as follows:

```kotlin
val engine = engine(::fitnessFn, genotype {
    chromosome {
        KnapsackChromosome.Factory(15) { KnapsackGene(items.random(Core.random)) }
    }
}) {
    populationSize = 100
    alterers = listOf(Mutator(0.03), SinglePointCrossover(0.2))
    limits = listOf(SteadyGenerations(20), GenerationCount(100))
    statistics = listOf(StatisticPrinter(1), StatisticPlotter(), StatisticCollector())
}
```

# Fitness Function

The _Fitness Function_ will calculate the fitness of a given genotype by summing the values of the
items in the knapsack.
If the weight of the knapsack is greater than the maximum weight (it is "invalid"), the fitness is
reduced by the difference between the weight and the maximum weight.

```kotlin
private fun fitnessFn(genotype: Genotype<Pair<Int, Int>>): Double {
    val items = genotype.flatten()
    val value = items.sumOf { it.first }
    val weight = items.sumOf { it.second }
    return value - if (!genotype.verify()) {
        abs(MAX_WEIGHT - weight).toDouble() * 50
    } else 0.0
}
```

# Running the Engine

Finally, we can run the engine and print the results:

```kotlin
val result = engine.run()
println(engine.statistics.last())
println(result.best?.flatten()?.filter { it.first != 0 })
```

The output should look something like this:

```
------------ Statistics Collector -------------
-------------- Selection Times ----------------
|--> Offspring Selection
|   |--> Average: 0.4594594594594595 ms
|   |--> Max: 10 ms
|   |--> Min: 0 ms
|--> Survivor Selection
|   |--> Average: 0.4864864864864865 ms
|   |--> Max: 9 ms
|   |--> Min: 0 ms
--------------- Alteration Times --------------
|--> Average: 0.8108108108108109 ms
|--> Max: 14 ms
|--> Min: 0 ms
-------------- Evolution Results --------------
|--> Total time: 157 ms
|--> Average generation time: 4.135135135135135 ms
|--> Max generation time: 99 ms
|--> Min generation time: 0 ms
|--> Generation: 36
|--> Steady generations: 20
|--> Fittest: {  [ [(1, 1), (2, 1), (2, 1), (2, 1), (1, 1), (0, 0), (2, 1), (10, 4), (2, 1), (0, 0), (2, 1), (0, 0), (2, 1), (2, 1), (2, 1)] ]  -> 30.0 }
|--> Best fitness: 30.0
[(1, 1), (2, 1), (2, 1), (2, 1), (1, 1), (2, 1), (10, 4), (2, 1), (2, 1), (2, 1), (2, 1), (2, 1)]
```

![Evolution fitness](unbounded_knapsack_fitness.png)

**[Full code](https://github.com/r8vnhill/keen/blob/master/src/main/kotlin/cl/ravenhill/keen/examples/knapsack/UnboundedKnapsack.kt)**

# References
- Bergel, Alexandre. Agile Artificial Intelligence in Pharo: Implementing Neural Networks, Genetic Algorithms, and Neuroevolution. For Professionals by Professionals. New York: Apress, 2020.