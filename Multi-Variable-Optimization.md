The _Rastrigin Function_ is a non-convex function commonly used to benchmark optimization algorithms.

It is defined as

![f(x) = A n + \sum_{i = 1}^9 \left(x_i^2 - A \cos(2 \pi x_i)\right)](rastrigin_function.png)

where
- _A_ = 10
- _xᵢ_ ∈ [-5.12, 5.12]
- The global minimum is at 0 where _f(x) = 0_
- Minima are located wherever all coordinates are integers
- Maxima are located wherever all coordinates are exactly between integers (.5)
- The maximum function value for _xᵢ_ is located at _xᵢ_ ∈ [-4.5, ..., 4.5]

For this example we're going to find the minimum of the function in 2 dimensions.

# Fitness Function

The fitness function in this case is the implementation of the Rastrigin function.

```kotlin
private const val A = 10.0
private const val R = 5.12
private const val N = 2

private fun fitness(x: Genotype<Double>) = A * N + x.flatten().fold(0.0) { acc, gene ->
    acc + gene * gene - A * cos(2 * Math.PI * gene)
}
```

The implementation here is very straightforward and similar to the one in the [previous](Single-Variable-Function-Optimization) example.

# Engine setup

You'll notice that the engine setup is very similar to the one in the [previous](Single-Variable-Function-Optimization) example.

```kotlin
val engine = engine(::fitness, genotype {
    chromosomes = listOf(DoubleChromosome.Builder(2, -R..R))
}) {
    populationSize = 1000
    optimizer = FitnessMinimizer()
    alterers = listOf(Mutator(0.1), MeanCrossover(0.6))
    limits = listOf(SteadyGenerations(20))
    statistics = listOf(StatisticCollector())
}
```

# Results

Lastly, we can run the engine as usual to get a result similar to:
    
```
------------ Statistics Collector -------------
-------------- Selection Times ----------------
|--> Offspring Selection
|   |--> Average: 0.847457627118644 ms
|   |--> Max: 21 ms
|   |--> Min: 0 ms
|--> Survivor Selection
|   |--> Average: 0.9322033898305084 ms
|   |--> Max: 26 ms
|   |--> Min: 0 ms
--------------- Alteration Times --------------
|--> Average: 2.305084745762712 ms
|--> Max: 26 ms
|--> Min: 0 ms
-------------- Evolution Results --------------
|--> Total time: 940 ms
|--> Average generation time: 15.677966101694915 ms
|--> Max generation time: 247 ms
|--> Min generation time: 3 ms
|--> Generation: 59
|--> Steady generations: 20
|--> Fittest: {  [ [-1.3846317663753684E-9, -3.728450558948685E-10] ]  -> 0.0 }
|--> Best fitness: 0.0
```

[Full code](https://github.com/r8vnhill/keen/blob/master/src/main/kotlin/cl/ravenhill/keen/examples/optimization/RastriginFunction.kt)