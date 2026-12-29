
## Mergesort {#sorting-2:mergesort}

::: TODO
- Prio 2: add invariants?
:::

The problem of sorting an array is well suited for divide-and-conquer algorithms:
Split the array into parts, sort each part, and combine the sorted parts.
There are a few different ways in which to do the splitting and combining.

The basic idea of *Mergesort* is to
split the array in half,
recursively sort each half, and finally
*merge* the two sorted halves.
Splitting the array is straightforward --
just create two new arrays of half the size and copy over the elements.
The merge step is more complicated because it must return a sorted list;
it will be covered in the next section.

Unlike our other sorting algorithms, Mergesort is not in-place --
it makes a sorted copy of the array instead of swapping elements around.
The main reason is that it is very difficult to implement efficient in-place merging.
Splitting, on the other hand, is really easy to do in-place:
we can use indices to define the interval to be sorted recursively,
just as we do in Binary search (see @sec:sorting-1:binary-search).
But even if we split in-place, we still have to merge into a separate array.

The high-level algorithm is defined in [](#alg:mergesort),
omitting the details of how splitting and merging are performed.

::: {.algorithm #alg:mergesort}
#### Algorithm: Mergesort
To sort an array using Mergesort:

1. Stop if the array has zero or one elements, because it is already sorted.
2. Split the array into two halves of (roughly) equal size.
3. Recursively sort each half.
4. Merge the two sorted halves into the final sorted array.
:::

The pseudocode for Mergesort can look like this:

::: {.implementation #impl:mergesort}
#### Implementation: Mergesort
```pseudo
function mergeSort(arr):
    if arr.size <= 1:            // Base case: Array has one or zero elements.
        return a copy of arr
    (in1, in2) = split(arr)      // Split the array in two equal-sized parts.
    res1 = mergeSort(in1)        // Recursively sort the first half.
    res2 = mergeSort(in2)        // Recursively sort the second half.
    return merge(res1, res2)     // Merge the two sorted halves.
```
:::

::: dsvis
Here is a visualisation that illustrates how Mergesort works.

```{.jsav-embedded src="Sorting/mergesortAV.html" type="ss" name="Mergesort Visualisation"}
```
:::

### Merging {#sorting-2:merging}

The key to Mergesort is an efficient merge operation.
Merging is very easy to specify: take two sorted arrays and merge them into a single sorted array.
It is a bit more complicated to implement.
To develop the merge algorithm, consider how to build the result array from start to end.
The first element must be one of the first elements of the two input arrays, because they are both sorted.
The second element is decided in the same way, but ignoring the element we already copied.

To accomplish this we use two indices pointing to the next unmerged element in each input array,
and a third index pointing to the next empty cell in the result array.
In each iteration we compare the next elements in the input arrays,
and copy the smallest one to the result, then we increase the corresponding index pointers.
The process is described in [](#alg:mergesort-merge).

::: {.algorithm #alg:mergesort-merge}
#### Algorithm: Merge
To merge two sorted arrays into a sorted result array,
repeat this process until all elements from both input arrays have been merged:

1. Compare the first unmerged elements in the two input arrays.
2. Copy the smaller of the two to the next free position in the result array.
3. When one of the input arrays runs out of unmerged elements,
copy the remaining elements from the other array.
:::

There are many ways to implement this general algorithm.
Here is one possibility, where we keep pointers to the first unmerged elements in each array:

::: {.implementation #impl:mergesort-merge}
#### Implementation: Merge
```pseudo
function merge(arrA, arrB):
    result = new Array(arrA.size + arrB.size)
    a = b = 0  // a and b point to the next unmerged elements in arrA and arrB.
    for i in 0 .. result.size-1:
        // If we reach the end of arrB, or the arrA element is the smallest:
        if b >= arrB.size or (a < arrA.size and arrA[a] <= arrB[b]):
            result[i] = arrA[a]
            a += 1
        else: // Otherwise we reach the end of arrA, or the arrB element is the smallest:
            result[i] = arrB[b]
            b += 1
    return result
```
:::

Below is an illustration of the algorithm,
showing the first three steps of merging the two input arrays [H,M,T] and [C,I].
The arrows point to the first element of each array that has not yet been copied,
and in each step we do a single comparison to determine which element to copy.
In this case the comparison results are C<H, H<I, and I<M.
After these three comparisons we reach the end of the second array,
so the remaining elements from the first array (M and T) can be copied into the last two positions.

`\noindent`{=latex}
![](images/4.2-merge.svg)

`\noindent`{=latex}
Note how merge relies on both input arrays being sorted;
so this is a *precondition* of the function.
Its *postcondition* is that the merged result is also sorted,
and contains all elements from both input arrays.

### Mergesort example

@fig:mergesort-split-merge illustrates all split and merge steps performed for a larger example of $n=11$ elements.
Sometimes we cannot split evenly, so the array sizes in each level can differ by $\pm 1$.

![
    Mergesorting an array of 11 elements gives 4 recursive levels.
    To the left we see all levels of splitting, and to the right is the merging.
](images/4.2-split-and-merge.svg){#fig:mergesort-split-merge}

Note that the illustration does not reflect the order in which the split and merge steps are performed.
It might look like all splits are done first and then everything is merged,
but in reality the steps are intertwined.
To understand when splitting and merging are performed you need to understand how recursion works.
The very first merge will be of [A] and [L],
and this will be done *before* both [O,R,I] and [T,H,M,I,C] are split.
After [A] and [L] are merged to [A,L], this will be merged with [G] into [A,L,G].
Only then is [O,R,I] split, and
the subarray [A,L,G,O,R,I] will be entirerly sorted, *before* the algorithm even splits up [T,H,M,I,C].

Also note how each split step corresponds to a merge step.
For instance, since one of the splits results in [A,L,G], one of the merges has to result in [A,G,L].
An easy mistake to make when drawing the merge steps is to think that [G] and [O] should be merged,
but [G,O] is not an input to any recursive call.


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
#### Practice exercise: Mergesort

Now here is a full proficiency exercise to put it all together.

```{.jsav-embedded src="Sorting/mergesortPRO.html" type="pe" name="Mergesort Proficiency Exercise"}
```
:::

::: dsvis
Here is a visualisation for the merge step.

``` {.jsav-animation src="Sorting/mergeImplS1CON.js" links="Sorting/mergeImplS1CON.css" name="Mergesort Implementation Slideshow"}
```
:::


