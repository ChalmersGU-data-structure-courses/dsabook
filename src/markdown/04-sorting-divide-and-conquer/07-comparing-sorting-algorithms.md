
## Summary of sorting algorithms {#sorting-2:summary}

::: TODO
- Prio 2: maybe some more discussion about the time complexities, in relation to the table at the end
:::

In this chapter and [Chapter @sec:sorting-1]
we discussed four different sorting algorithms in quite some detail.
How do these algorithms compare to each other?

### In-place-ness

We defined an *in-place* sorting algorithm already in @sec:sorting-1:in-place-sorting:
if it modifies the input array directly and does not build a new array for the sorted result.
Usually one also requires that the algorithm does not allocate too much extra space while operating.

Selection sort and Insertion sort are clearly in-place because they do not create any additional array,
and they do not make any recursive calls and therefore the don't use up any additional memory.
Mergesort on the other hand is *not* in-place,
because when merging we have to allocate space for the temporary result array.

Quicksort is usually categorised as in-place, because it does not use a temporary array.
However, each recursive call allocates a small amount of memory to be able to continue after the call.
If Quicksort behaves nicely, it will only use *logarithmic* space for the recursive calls,
but if the pivot selection is bad, it will have *linear* space complexity.
So, we can say that Quicksort is an in-place algorithm as long as it is well-behaved.


### Stability

Often the array contains several elements that compare equal --
for example, if we want to sort an array of books by author,
it might contain several different books by the same author.
Sometimes it is desirable to maintain the initial ordering between two elements that compare equal.
<!-- OPENDSA: START -->
A sorting algorithm is said to be *stable* if it does not change the relative ordering of equal elements.
<!-- OPENDSA: END -->

Insertion sort only swaps adjacent elements,
so if we make sure to never swap equal elements their internal ordering will never change.
A similar argument holds for Mergesort:
we just have to make sure to always select the element from the left array when merging two equal elements.
Therefore, both Insertion sort and Mergesort are stable algorithms, if implemented correctly.

However, neither Selection sort nor Quicksort are stable.
The reason for this is that they can swap elements far away from each other,
and this can disturb their internal order with an unlucky third element
which is equal to one of the swapped elements.

::: {.example #ex:selection-sort-not-stable}
#### Example: Why Selection sort is not stable
Here is an example that shows why Selection sort is not stable.
Assume that we want to sort the array $[c_1,b,c_2,a,c_3]$,
where $c_1$, $c_2$ and $c_3$ compare equal to each other (but $a<b<c_i$).
In the first iteration of Selection sort we find the smallest element ($a$), and swaps with the first ($c_1$).
After this the array is $[a,b,c_2,c_1,c_3]$, which is already sorted (since $c_1=c_2=c_3$).
And since the array is sorted, it will not change any further,
so Selection sort changed the internal order between the three equal $c$ elements.
:::


### Relations between the algorithms

You might think that the simple algorithms from [Chapter @sec:sorting-1]
have nothing at all in common with the divide-and-conquer algorithms from this chapter.
But in fact they are tightly connected.

#### Insertion sort as a variant of Mergesort

Mergesort splits the input array into two equal-size arrays.
But what happens if we split in another way?
Let us try to always split as far right as possible --
so that the right array half only contains one element.
In this case the merge function will always get a size-1 array as its second argument,
and merging its single element is the same as inserting it into a sorted array.
This is exactly what Insertion sort does!
So conceptually, we can view Insertion sort as a corner case of Mergesort, where we split very unevenly.

#### Selection sort as a variant of Quicksort

What happens if we are extremely unlucky (or stupid) with the pivot selection in Quicksort?
Let us say that we always select the smallest possible element as pivot.
This means that the lower partition will always be empty,
and the upper partition will decrease by one in each step.
The first time we will find the smallest element and put it first in the array.
The second time we will find the second smallest element and put it after the first.
Next time we will find the third smallest element and put it after the second, and so on.
This is exactly how Selection sort works!
So conceptually, we can view Selection sort as a corner case of Quicksort, where we partition very unevenly.


### Time complexity

@Fig:sorting-complexities shows a summary of the time complexities for the four algorithms,
in terms of their required number of comparisons and swaps in the best and worst cases.

<div id="fig:sorting-complexities">
+-------------------+-------------------------------+-------------------------------+
|                   | Comparisons                   | Swaps                         |
|                   +---------------+---------------+---------------+---------------+
|                   | Best case     | Worst case    | Best case     | Worst case    |
+:==================+:=============:+:=============:+:=============:+:=============:+
| Selection sort    | $O(n^2)$      | $O(n^2)$      | $O(n)$        | $O(n)$        |
+-------------------+---------------+---------------+---------------+---------------+
| Insertion sort    | $O(n)$        | $O(n^2)$      | $O(1)$        | $O(n^2)$      |
+-------------------+---------------+---------------+---------------+---------------+
| Mergesort         | $O(n\log(n))$ | $O(n\log(n))$ | $O(n\log(n))$ | $O(n\log(n))$ |
+-------------------+---------------+---------------+---------------+---------------+
| Quicksort         | $O(n\log(n))$ | $O(n^2)$      | $O(n\log(n))$ | $O(n^2)$      |
+-------------------+---------------+---------------+---------------+---------------+

Time complexities for the sorting algorithms from [Chapter @sec:sorting-1] and [-@sec:sorting-2].
</div>

Notice that Selection sort uses the least number of swaps,
and Insertion sort has the fastest best-case complexity.
But Mergesort has the best worst-case time complexity, and this is what counts when sorting large arrays.

What is not possible to see in the table is that
Quicksort is actually a very good algorithm if we have a good pivot selection strategy.
In addition, the table does not tell us that Selection sort and Insertion sort
are faster on small arrays because of their smaller constants.
