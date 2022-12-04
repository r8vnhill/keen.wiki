The _Knapsack Problem_ is a well known **combinatorial optimization** problem. 
It consists of finding the best combination of items to put in a knapsack, given a set of items with
their respective weights and values. 
The goal is to maximize the total value of the items in the knapsack, while keeping the total weight
of the items in the knapsack below the knapsack's capacity.

In this example, we'll be showing how to extend _Keen: Evolutionary_ to solve the Knapsack Problem.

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

- ``mutate()``: This method will be called when the gene needs to be mutated. 
  In this case, we'll just return a new gene with a random item from the list of items.
- ``duplicate(dna)``: This is the method that will create new genes by duplicating the given ``dna``.
  In this case, we'll just return a new gene with the same item as the given ``dna``.
- 
```kotlin
class KnapsackGene(override val dna: Pair<Int, Int>) : Gene<Pair<Int, Int>> {
    override fun mutate() = KnapsackGene(items.random(rng.asKotlinRandom()))

    override fun duplicate(dna: Pair<Int, Int>) = KnapsackGene(dna)

    override fun toString() = "(${dna.first}, ${dna.second})"
}
```

There are a few things to note here:

- The ``rng`` variable is a ``Random`` instance that is provided by the ``Core`` object, which is
  an object that has variables and functions that are accessible from anywhere in the code.
  It is used to generate random numbers and by default is seeded with the current time in 
  milliseconds.
- The ``asKotlinRandom()`` extension function is used to convert the ``Random`` instance to a 
  ``kotlin.random.Random`` instance, which is the type that the ``random()`` function expects.
- The ``toString()`` method is used to print the gene in a more readable way.

Next we need to define the ``KnapsackChromosome`` class, which will represent the knapsack itself.
It will be a ``Chromosome`` of type ``Pair<Int, Int>``.

There's only one method we need to override to implement a ``Chromosome``, that being the 
``duplicate(genes)`` method.
This method will be called when the chromosome needs to be duplicated from a list of genes.
In this case, we'll just return a new chromosome with the given genes.

Additionally, we'll also override the ``verify()`` method that will check if the knapsack exceeds
the maximum weight.
If it does, the chromosome will be marked as invalid and will be discarded.

Also, we'll make our own implementation of the ``KnapsackChromosome`` factory, this is not 
necessary, but recommended since it will allow us to create chromosomes more easily.
The factory will implement the ``Chromosome.Factory`` interface, which requires us to implement
the ``make()`` method, which will be used to create new chromosomes.

```kotlin
class KnapsackChromosome(override val genes: List<KnapsackGene>) : Chromosome<Pair<Int, Int>> {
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
    chromosomes =
        listOf(KnapsackChromosome.Factory(15) { KnapsackGene(items.random(rng.asKotlinRandom())) })
}) {
    populationSize = 5000
    alterers = listOf(Mutator(0.03), SinglePointCrossover(0.06))
    limits = listOf(SteadyGenerations(20), GenerationCount(100))
    statistics = listOf(StatisticPrinter(1), StatisticCollector())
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
|   |--> Average: 5.1923076923076925 ms
|   |--> Max: 51 ms
|   |--> Min: 1 ms
|--> Survivor Selection
|   |--> Average: 3.1923076923076925 ms
|   |--> Max: 36 ms
|   |--> Min: 1 ms
--------------- Alteration Times --------------
|--> Average: 5.346153846153846 ms
|--> Max: 64 ms
|--> Min: 0 ms
-------------- Evolution Results --------------
|--> Total time: 7362 ms
|--> Average generation time: 282.5 ms
|--> Max generation time: 2846 ms
|--> Min generation time: 139 ms
|--> Generation: 26
|--> Steady generations: 20
|--> Fittest: {  [ [(2, 1), (0, 0), (10, 4), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (10, 4), (0, 0), (2, 1), (0, 0), (0, 0), (10, 4), (2, 1)] ]  -> 36.0 }
|--> Best fitness: 36.0
[(2, 1), (10, 4), (10, 4), (2, 1), (10, 4), (2, 1)]
```

**[Full code](https://github.com/r8vnhill/keen/blob/master/src/main/kotlin/cl/ravenhill/keen/examples/knapsack/UnboundedKnapsack.kt)**

# References
- Bergel, Alexandre. Agile Artificial Intelligence in Pharo: Implementing Neural Networks, Genetic Algorithms, and Neuroevolution. For Professionals by Professionals. New York: Apress, 2020.