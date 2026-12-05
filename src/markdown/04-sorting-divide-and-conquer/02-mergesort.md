
## Mergesort {#sorting-2:mergesort}

::: TODO
- Prio 2: add invariants?
:::

The problem of sorting an array is well suited for divide-and-conquer algorithms:
Split the array into parts, sort each part, and combine the sorted parts.
There are a few different ways in which to do the splitting and combining.

The idea of *Mergesort* is to simply split the array in half and recursively
sort each half.
That leaves us only with the problem of *merging* two sorted arrays into a
single sorted array. [](#alg:mergesort)
defines the high-level algorithm, omitting the details of
how splitting and merging is performed.

::: {.algorithm #alg:mergesort}
#### Algorithm: Mergesort

To sort an array using Mergesort:
If the array has one or zero elements, it is already sorted. Otherwise:

1. Split the array into two halves of (roughly) equal size.
2. Recursively sort each half.
3. Merge the two sorted halves into the final sorted array.

Unlike our other sorting algorithms, Mergesort is not
in-place -- it makes a sorted copy of the array instead
of swapping elements around. Pseudocode:

    // Make a sorted copy of the array arr (not in-place)
    mergeSort(arr):
        if arr.size <= 1:                // Base case: Array has one or zero elements
            return a copy of arr
        (in1,in2) = split(arr)           // split arr in two equal sized parts
        res1 = mergeSort(in1)            // Recursively Mergesort the first half
        res2 = mergeSort(in2)            // Recursively Mergesort the second half
        return merge(res1, res2)         // Merge the two sorted halves

Split is a very simple function. In practice it would not even do any copying,
just use indices to define two segments to be sorted separately.
Merge is covered in [](#alg:mergesort-merge).
:::

::: dsvis
Here is a visualisation that illustrates how Mergesort works.

```{.jsav-embedded src="Sorting/mergesortAV.html" type="ss" name="Mergesort Visualisation"}
```
:::

### Merging {#sorting-2:merging}

The key to Mergesort is an efficient merge operation.
Merging is easy to specify: Take two sorted arrays and merge them into a single
sorted array.
To develop the merge algorithm, consider how to build the result
array from start to end. The smallest element must be the
smallest of the first elements of the two input arrays, so that goes first in the output. The second is done the same way, but ignoring the element we
already copied.
This image illustrates the process nicely, showing the first
three steps of merging two input arrays (`[1,3]` and `[2,5,7]`):

![](images/4.2-merge.svg)

`\noindent`{=latex}
The arrows point to the first element of each array that has not yet been copied,
and in each step we do a single comparison to determine which element to copy
(here the comparison results are $1<2$, $2<3$, and $3<5$).

After these three comparisons, the first array is depleted, so we copy the remaining
elements from the second array ($5$ and $7$) into the last two positions.
[](#alg:mergesort-merge) gives a full definition of this algorithm.

::: {.algorithm #alg:mergesort-merge}
#### Algorithm: Merge

To copy two sorted arrays into a sorted result array,
repeat this process until one of the arrays is empty:

1. Compare the first of the remaining elements in two input arrays.
2. Copy the smallest of the two to the next position in the result array.
3. Consume the copied element from the input array.

After this process is done, copy all remaining elements from the non-empty
input array to the end of the result array.

Note that we do not need to remove elements from the input arrays,
we keep an index for each that points to the first
element that has not yet been copied:

    // Merge two sorted array
    merge(arrA, arrB):
        result = new Array(arrA.size + arrB.size)
        firstA = 0; firstB = 0              // Pointers to the input arrays
        i = 0                               // Pointer to the next output position
        // while there are elements left in both arrays
        while (firstA < arrA.size and firstB < arrB.size):
            if arrA[firstA] <= arrB[firstB]:
                result[i] = arrA[firstA]    // Take from array A
                firstA += 1
            else:
                result[i] = arrB[firstB]    // Take from array B
                firstB += 1
            i += 1                          // Move the output position forward

        // Copy all elements from whichever array has remaining elements (only one loop runs)
        for x in firstA .. arrA.size-1:
            result[i] = arrA[x]
            i += 1
        for x in firstB .. arrB.size-1:
            result[i] = arrB[x]
            i += 1
        return result

:::

Note how `merge(a,b)` relies on both `a` and `b` being sorted; this is a precondition of the function.
Its postcondition is that the merged result is also sorted,
and contains all elements from both input arrays.

### Mergesort example

Understanding how recursion works is central to understanding Mergesort.
For an example like `[D,A,C,B]`,
the first merge is `merge([D],[A])`, then `merge([C],[B])` and finally `merge([A,D],[B,C])`.

@fig:mergesort-split-merge illustrates all split and merge steps performed for a larger example of $n=11$ elements.
Sometimes we cannot split evenly, so the array sizes in each level can differ by $\pm 1$.

![
    Mergesorting an array of $n=11$ elements.
    To the left we see all levels of splitting, and to the right is the merging.
    There are $k=\lceil\log_2(n)\rceil$ levels.
](images/4.2-split-and-merge.svg){#fig:mergesort-split-merge}

Note that the illustration does not reflect the order in which the split and merge steps are performed.
The first merge would be `merge([A],[L])`, then `merge([A,L],[G])`, followed by `merge([O],[R])`.
The subarray `[A,L,G,O,R,I]` will be entirety sorted, *before* the algorithm even splits `[T,H,M,I,C]` up.

Also note how each split step corresponds to a merge step, for instance since one of the splits results in `[A,L,G]`,
one of the merges has to result in `[A,G,L]`. An easy mistake to make when drawing the merge steps is to think that `[G]` and `[O]` should be merged, but `[G,O]` is not an input array to any recursive call.

::: dsvis
Here is a visualisation for the merge operation.

``` {.jsav-animation src="Sorting/mergesortCON.js" name="Merging Slideshow"}
```
:::

::: dsvis
#### Practice exercise: Merging

Here is a Mergesort warmup exercise to practice merging.

```{.jsav-embedded src="Sorting/MergesortMergePRO.html" type="ka" name="Mergesort Merging Proficiency Exercise"}
```
:::

::: dsvis
#### Practice exercise: Merge sort

Now here is a full proficiency exercise to put it all together.

```{.jsav-embedded src="Sorting/mergesortPRO.html" type="pe" name="Mergesort Proficiency Exercise"}
```
:::

::: dsvis
Here is a visualisation for the merge step.

``` {.jsav-animation src="Sorting/mergeImplS1CON.js" links="Sorting/mergeImplS1CON.css" name="Mergesort Implementation Slideshow"}
```
:::


