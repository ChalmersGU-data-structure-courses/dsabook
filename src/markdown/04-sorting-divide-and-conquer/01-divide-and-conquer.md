
## Recursion and divide-and-conquer {#sorting-2:divide-and-conquer}

::: TODO
- Done?
:::

Recursion is a problem-solving method in which we reduce a large problem into one or more smaller sub-problems,
each of which is of a similar kind as the original problem.
This means that we can use the same approach again, to reduce each of the sub-problems into even smaller sub-sub-problems,
and so on until the sub-sub-sub-problems become trivial to solve.

An algorithm is recursive if it calls itself repeatedly.
The main risk with implementing a recursive algorithm is that it fails to terminate.
To be certain that it never gets stuck in infinite recursion, it must have two parts:

- The [base case]{.term} handles simple input that can be solved without resorting to a recursive call.

- The recursive part contains one or more recursive calls,
and the input to each of these calls must be "smaller"
(or "closer" to the base case) than the input of the original call.

Recursion is very similar to *mathematical induction*,
and proving that a recursive algorithm is correct is usually done using induction.
Recursion can be difficult to grasp because it requires a different way of thinking about problems.
One way to think about it is as "delegation":
if you want to solve a problem that is too big for you to handle,
you can divide it into smaller problems, and then delegate each of these problems to a friend --
you don't have to know how the friend solves their problem, as long as they return a solution back to you.
The main difference from this analogy, is that a recursive algorithm delegates the sub-problem *to itself* and not to some friend.

::: {.example #ex:recursive-binsearch}
#### Example: Recursive binary search

Binary search finds an element in a sorted array by repeatedly reducing the search interval by half.
In @sec:sorting-1:binary-search we implemented an *iterative* version,
using a simple `while`-loop that continues as long as the interval is nonempty.
However, it can also be implemented using recursion.
Just as in the iterative version we need to store the search interval using a *start* and an *end* index.
But instead of using a loop, the function calls itself recursively with a smaller and smaller interval.
There will be two base cases, where we do not continue recursing:

- if the interval is empty (*start* > *end*)
- if the middle element is what we search for

If the search key is smaller or larger than the middle element, we call ourselves with an updated interval.
Here is pseudocode for recursive binary search.
Note that we have to give the interval as arguments to the function,
and our first call must be `binarySearch(arr,key,0,arr.size-1)`.

```pseudo
function binarySearch(arr, key, start, end):
    if start > end: return null     // Base case: the key is not in the array
    mid = (start + end) / 2
    if key = arr[mid]: return mid   // Base case: we found the key
    if key < arr[mid]: return binarySearch(arr, key, start, mid-1)
    if key > arr[mid]: return binarySearch(arr, key, mid+1, end)
```
:::


### Divide-and-conquer algorithms

Sometimes it is possible to divide a problem into *more than one* sub-problem which we solve recursively,
and this is the basis for *divide-and-conquer* algorithms.
For divide-and-conquer to be an improvement of a "traditional" iterative solution,
it is important that each step divides the problem into more than one sub-problems,
but also that each sub-problem should be approximately the same size.
Divide-and-conquer algorithms are usually very difficult to make iterative,
so they are the perfect use case for recursion.
An example of a recursive algorithm that is *not* divide-and-conquer is recursive binary search:
it divides the problem into *one* smaller problem, not two.

The general idea of divide-and-conquer ([](#alg:divide-and-concquer)) is easy to formulate:
To solve a problem $p$, we first divide $p$ into several sub-problems of similar size,
then solve each sub-problem, and finally combine their solutions into the solution of $p$.
Note that the final step, to combine the solutions, is as important as dividing the problem.

There are many standard examples of divide-and-conquer algorithms:
multiplication of large numbers, matrix multiplication,
geometric algorithms, syntactic parsing, calculating Fourier transforms, and of course, sorting.

::: {.algorithm #alg:divide-and-concquer}
#### Divide and conquer
To solve a problem $p$ using divide-and-conquer:

1. If $p$ is small enough, solve it directly (the base case).
2. Otherwise, divide $p$ into several smaller problems $p_1$, ..., $p_k$, of similar size,
3. solve each of $p_1$, ..., $p_k$, giving the solutions $s_1$, ..., $s_k$,
4. and finally combine the solutions $s_1$, ..., $s_k$ into the solution of $p$.
:::

#### Divide-and-conquer sorting

In this chapter we will see how divide-and-conquer can be used to derive two efficient sorting algorithms, Mergesort and Quicksort.
Both Mergesort and Quicksort split the array into two sub-arrays, which can be sorted independently of each other.
The key point to making the algorithms efficient is that the sub-arrays must be (approximately) the same size,
so that the problem sizes are (approximately) halved in each recursive call.

Most divide-and-conquer algorithms spend most of their time in one of the two main steps.
Either they do the heavy work in the divide step (making combining trivial),
or most work is in the combine step (making dividing easy).
Mergesort is of the latter kind, where the main bulk of work goes into *merging* two sorted arrays.
Quicksort, on the other hand, is divide-heavy and spends most of its time into *partitioning* the array.
