The _Meeting Room Scheduling Problem_ is a problem where we have a set of meetings that we want to
schedule in a set of rooms.
The goal is to find the best schedule for the meetings, where the best schedule is the one that uses
the minimum amount of rooms to hold all the meetings without overlapping.

In this example, we will **extend** _Keen_ to model the _Meeting Room Scheduling Problem_.

# Setup

The first step is to define the meetings that we want to schedule.
For this, we can use a _data class_ to represent a meeting, which will have a start time, and an end 
time.
We'll also define a list of meetings that we want to schedule.

```kotlin
data class Meeting(val start: Int, val end: Int)

private val meetings =
    listOf(
        Meeting(1, 3),
        Meeting(2, 3),
        Meeting(5, 6),
        Meeting(7, 9),
        Meeting(4, 7),
        Meeting(8, 10),
        Meeting(2, 7),
        Meeting(3, 4),
        Meeting(1, 5),
        Meeting(3, 6),
        Meeting(4, 5)
    )
```

For this problem, we could define our own genes and chromosomes, but we'll be using a simpler 
approach.
Notice that the problem is very similar to the _[Zero-One Knapsack Problem]()_, where we have a set of
items with their respective weights and values, and we want to find the best combination of items to
put in a knapsack, given a knapsack's capacity.