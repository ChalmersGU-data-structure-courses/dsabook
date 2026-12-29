
## Variants and optimisations {#sorting-2:variants}

::: TODO
- Prio 1: new section with snippets copied from other places, rewrite text
- Prio 1: we need an introduction text before 4.5.1
- Prio 1: join the two texts about backoff sorting algorithm
:::

In this section we discuss various variants and optimisations
of the basic Mergesort and Quicksort algorithms.

### Using a backoff sorting algorithm {#sorting-2:backoff-algorithm}

Mergesort and Quicksort are much faster than Insertion and Selection sort for large arrays because of the better complexity.
But when the arrays are small (perhaps fewer than 50 elements), the "slower" algorithms are actually faster.
The reason for this is that Mergesort and Quicksort are more complex which leads to larger constant factors.

This fact, that there are algorithms that are faster on small arrays, can be used for a very simple optimisation.
Whenever the size of the array interval is small enough,
we can call Insertion or Selection sort on that interval instead of continuing with Mergesort or Quicksort.

Note that this will not change the time complexity of the implementation,
but it can nonetheless improve the speed by a considerable amount.
Also note that the exact cutoff depends a lot on what computer you have, what programming language you use, etc.
The only way to know which interval size is the optimal cutoff is to do a lot of empirical testing,
but on modern machines the answer is probably somewhere between 10 and 100.


### Bottom-up Mergesort {#sorting-2:bottomup-mergesort}

Mergesort starts by cutting up the array in smaller and smaller slices,
and it has to split all the way down to a bunch of singleton arrays before it can start merging them.
This can be seen in the left part of @fig:mergesort-split-merge`\parpageref{}`{=latex}, which shows all the splitting steps.
Is all this recursive splitting really necessary?

There is a version of Mergesort that short-circuits the splitting
by dividing the whole array into singleton arrays already from the start.
Then it does one pass over this whole array of arrays and merges each pair of singletons into two-element arrays.
And then each pair of two-element arrays into four-element arrays, and so on until we have merged the whole array.
The structure is exactly as the figure earlier showing the merging steps.
This variant is called *bottom-up Mergesort* (as opposed to the original top-down Mergesort).
Bottom-up Mergesort can be implemented without recursion,
where every level instead becomes an iteration in an outer loop.
But just as the top-down variant it still needs to allocate additional space for the merging.


#### Run-based Mergesort

If we implement bottom-up Mergesort we can be even smarter.
Instead of splitting the array into the smallest possible parts (that is, singleton arrays),
we can make use of the "natural order" that's already in the array.
Even an array which is very random contains sorted subarrays.
For example, assume we want to sort the following array:

$$ [3, 88, 65, 34, 42, 67, 7, 65, 99, 8] $$

We can start by dividing it into already-sorted arrays, which are called *runs*:

$$ [3, 88], \; [65], \; [34, 42, 67], \; [7, 65, 99], \; [8] $$

Now we can continue merging smaller arrays into larger.
This version is called *run-based Mergesort*, and it is one of the most efficient sorting algorithms.
For example, it is what Python uses as its standard sorting algorithm.

<!-- There is a lot more that can be said about run-based Mergesort. -->
One thing that has a big effect on the runtime is in which order we choose to merge the runs
-- we want the runs to be as equal as possible in size.
But we do not discuss different strategies for doing that, it is out of scope for this introductory book.

<!-- Not included, because we don't have space for explaining why it works to use a queue:
    function runbasedMergesort(list):
        q = new Queue()
        for elem in list:
            if q is empty or elem < run[-1]:
                run = []
                q.enqueue(run)
            run.append(elem)
        while len(q) > 1:
            list1, list2 = q.dequeue(), q.dequeue()
            q.enqueue(merge(list1, list2))
        return q.dequeue()
-->

:::: online
There are many different strategies to do this,
and the following blog post gives a good introduction if you are interested:

> https://www.wild-inter.net/publications/munro-wild-2018
::::


### Mergesort with a single temporary array {#sorting-2:mergesort-temp-array}

Mergesort as it is described in @sec:sorting-2:mergesort creates a lot of
arrays of various sizes, and most of them are small and temporary.
This is quite inefficient, because it takes some time to allocate memory for a new array,
which will be destroyed directly when merge is finished.

Mergesort is not in-place, so we cannot entirely get rid of the extra allocation,
but a simple optimisation is to create one single temporary array before the very first recursive call,
and reuse this array in all invocations of merge.
The implementations in [](#alg:mergesort) and [](#alg:mergesort-merge) must be modified a little,
but this is left as an exercise for the reader.

Bottom-up Mergesort is particularly easy to implement using a single temporary array.
In each iteration we merge from one array into the other,
and then we switch the arrays and merge back into the original in the next iteration.


### Quicksort variants {#sorting-2:quicksort-variants}

Now we turn our focus to Quicksort, to discuss some variants and things we can do to improve its efficiency.


#### Shuffle the array

As explained in @sec:sorting-2:quicksort-complexity, if we use a random pivot we get a good asymptotic behaviour,
because the expected worst-case complexity will be $O(n\log(n))$.
One alternative to using a random pivot is to *shuffle* the array before sorting, that is, rearranging it in random order.
This only has to be done once before Quicksort begins, not in every recursive call.
The main advantage is that then we can safely use the simplest pivot selection strategy, take-first (see @sec:sorting-2:pivot-selection).
<!-- And if we use the take-first pivot strategy we do not have to swap the pivot with the first element at the start of every partitioning.
Depending on the computer and programming language, this can yield a slight improvement compared to using a random pivot. -->


#### Alternative partitioning approaches

The algorithm from @sec:sorting-2:partitioning is called *Hoare* partitioning;
another common algorithm is *Lomuto* partitioning.^[
    The algorithms are named after the computer scientists C.A.R. Hoare and Nico Lomuto.
]
Both use two pointers *lower* and *upper*,
but in Lomuto's algorithm both pointers begin at the *start* of the interval and move in the same direction.
The invariant is that elements between the start of the interval and *lower* are smaller than the pivot,
and elements between *lower* and *upper* are larger or equal.
Furthermore, the pivot is swapped with the *last* element, not the first.

    function partition(arr, start, end, p) -> Int:
        swap(arr, p, end)              // Swap the pivot with the last element.
        pivot = arr[start]             // Remember the pivot value, and
        lower = start                  // initialise the lower pointer.
        for upper in start .. end-1:   // Iterate the upper pointer over the interval.
            if arr[upper] <= pivot:        // If the upper element is smaller than the pivot,
                swap(arr, lower, upper)        // Swap the lower and upper elements,
                lower += 1                     // and increase the lower pointer.
        swap(arr, end, lower)          // Finally, swap the pivot into place, and
        return lower                   // return the new position of the pivot.

Lomuto's partitioning scheme makes for a very simple and intuitive implementation,
but it is slightly less efficient than Hoare's, because it makes more swaps.
It also does not work well for arrays with many equal elements.


#### Three-way quicksort

If the array contains many equal elements, there is a small optimisation we can do to the partitioning scheme.
The Hoare algorithm in @sec:sorting-2:partitioning divides the array into one lower part, then the pivot, and finally the upper part.
If the array happens to contain many duplicates of the pivot, it would be useful to put all of them next to each other.
This means that we should partition the array into *three* parts:
the lower part, the equal part, and the upper part.
Our improved partitioning algorithm then has to return *two* indices, giving the end of the lower part and the beginning of the upper.
Assuming that we have such an algorithm, the final Quicksort algorithm can be described like this:

1.  Select an initial pivot.
2.  Partition the interval *start...end* by the pivot, returning indices *p* and *q*.
    Everything between *p*+1 and *q*--1 is now equal to the pivot.
3.  Sort the interval *start...p*, and the interval *q...end*.

Three-way partitioning is also called the *Dutch national flag problem*,
and the most common algorithm for solving it is a modification of the Lomuto partitioning scheme from above.


<!--
:::::: online

## Special-purpose sorting algorithms

::: TODO
- Prio 3: write this section
    - It's not possible to make a generic sorting algorithm better than n log(n), but if the data is restricted we can
    - non-comparative sorting
:::

### Distribution sorting

::: TODO
- counting sort: keys are finite range of integers
- bucket sort: hashable keys (refer to hashing chapter)
- binsort (referred in chapter 7)
:::

### Sorting strings (or other kinds of sequences)

::: TODO
- Radix sort: sorting strings or numbers as digit sequences (or bit sequences)
- Multi-key Quicksort (aka three-way radix Quicksort)
- Example: Suffix arrays
:::

### Cocktail shaker sort

- aka, bidirectional bubble sort

### Gnome sort

- variant of insertion sort

### Binary insertion sort

- Improvement of insertion sort

### Shell sort

- Improvement of insertion sort

### Heapsort

- Improvement of selection sort
- See later chapter

::::::
-->
