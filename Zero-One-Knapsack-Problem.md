The _0/1 Knapsack Problem_ is a variation of the _Knapsack Problem_ where the knapsack has a fixed 
capacity and each item can only be used once.

We could solve this problem using the same approach as the 
_[Unbounded Knapsack Problem](https://github.com/r8vnhill/keen/wiki/Unbounded-Knapsack-Problem)_, 
but we'll see that there is a more efficient way to solve this problem.

# Setup

First, let us define the maximum capacity of the knapsack, and the items that we want to put in it.

```kotlin
private const val MAX_WEIGHT = 15

private val items = listOf(4 to 12, 2 to 1, 2 to 2, 1 to 1, 10 to 4, 0 to 0)
```

The items are represented as a list of pairs, where the first element is the weight of the item, and 
the second element is the value of the item.

Now, let's see how we can represent the solution to this problem.

Since each element in the list of items can only be used once, we can represent the solution as a 
binary string, where each bit represents whether an item is held in the knapsack or not.

For example, the binary string `10101` represents the solution where the first, third, and fifth 
items are held in the knapsack.

With this representation, we can define the **fitness function** as follows:

```kotlin
private fun fitnessFn(genotype: Genotype<Boolean>) =
    (genotype.flatten() zip items)
        .sumOf { (isInBag, item) -> if (isInBag) item.first else 0 }
        .let { if (it > MAX_WEIGHT) it - MAX_WEIGHT else it }
        .toDouble()
```

A few things to note here:

- The ``zip`` function is used to combine the list of genes with the list of items. This means that 
  the first element of the resulting list will be a pair of the first gene and the first item, the 
  second element will be a pair of the second gene and the second item, and so on.
- We use the ``sumOf`` function to sum the weights of the items that are held in the knapsack only 
  if it is present in the knapsack.
- If the total weight of the items in the knapsack is greater than the maximum capacity of the 
  knapsack, we subtract the difference from the fitness value. This is done to penalize solutions 
  that exceed the maximum capacity of the knapsack.

Now, we can define our engine:

```kotlin
val engine = engine(::fitnessFn, genotype {
    chromosomes = listOf(BoolChromosome.Factory(items.size, 0.5))
}) {
    populationSize = 500
    alterers = listOf(Mutator(0.03), SinglePointCrossover(0.06))
    limits = listOf(SteadyGenerations(10))
    statistics = listOf(StatisticCollector())
}
```

# Results

Let's run the engine and see what we get:

```kotlin
val result = engine.run()
```

```kotlin
println(engine.statistics.first())
result.best?.flatten()
    ?.mapIndexed { index, b -> if (b) items[index] else null }
    ?.filterNotNull()
    .let { println("Items: $it") }
```

This yields the following output:

```text
------------ Statistics Collector -------------
-------------- Selection Times ----------------
|--> Offspring Selection
|   |--> Average: 2.3636363636363638 ms
|   |--> Max: 15 ms
|   |--> Min: 0 ms
|--> Survivor Selection
|   |--> Average: 2.1818181818181817 ms
|   |--> Max: 14 ms
|   |--> Min: 0 ms
--------------- Alteration Times --------------
|--> Average: 4.818181818181818 ms
|--> Max: 30 ms
|--> Min: 0 ms
-------------- Evolution Results --------------
|--> Total time: 497 ms
|--> Average generation time: 43.63636363636363 ms
|--> Max generation time: 373 ms
|--> Min generation time: 6 ms
|--> Generation: 11
|--> Steady generations: 10
|--> Fittest: {  [ 01001|10 ]  -> 15.0 }
|--> Best fitness: 15.0
Items: [(4, 12), (1, 1), (10, 4)]
```

[Full code](https://github.com/r8vnhill/keen/blob/master/src/main/kotlin/cl/ravenhill/keen/examples/knapsack/ZeroOneKnapsack.kt)

# References
- Bergel, Alexandre. Agile Artificial Intelligence in Pharo: Implementing Neural Networks, Genetic Algorithms, and Neuroevolution. For Professionals by Professionals. New York: Apress, 2020.