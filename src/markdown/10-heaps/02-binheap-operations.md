
## Operations on binary heaps {#heaps:binheap-operations}

::: TODO
- Prio 1: put the pseudocode of `removeMin` into algo. 10.7?
- Prio 2: do we want to split `add` into `add` and `bubble_up`? and split `removeMin` into `removeMin` and `bubble_down`?
- Prio 2: do we want a subsection for complexity? (after 10.2.2 or 10.2.3) - now that is hidden in the text
:::

When implementing a data structure, it is often helpful to encode the invariants explicitly and verify them,
possibly using assertions, within the various operations.
This can make it easier to detect errors and ensure that the data structure remains valid after each modification.
As a simple example, we define a function that verifies that a given binary heap satisfies the *heap property*:

```pseudo
function checkHeapProperty(heap):
    for pos in 1 .. heap.size-1:
        if heap[pos] < heap[parent(pos)]:
            return false
    return true
```

Note that we start the iteration from position $1$.
This is because position $0$ contains the root of the tree, and the root doesn't have a parent.

When modifying a data structure that must satisfy an invariant,
the goal is to update the structure while ensuring the invariant still holds.
In practice, it is often easier to separate these steps:
first perform the modification, even if this temporarily breaks the invariant, and then repair the structure to restore it.
We will follow this approach when defining the binary heap operations in this section.

Recall from @sec:ADTs:priority-queues that a priority queue can be modified using two main operations:
to insert an element, and to remove the highest-priority element.
How can we implement those two in a binary heap?

### Inserting into a heap {#heaps:binheap-insert}

We want to be able to add elements to our heap.
Since we are using a dynamic array, there is only one place where we can insert a new element: at the end of the array.
However, the newly inserted element is not necessarily in the correct position, so the insertion may temporarily violate the heap invariant.
We must therefore restore the heap property after adding the new element.

The new element might have higher priority than its parent.
If this happens, we swap the new element with its parent.
We then repeat the same check from the new position, because the element may still have too high priority to remain there,
until the element either reaches the root or has a parent with at least as high priority.
The process is specified in [](#alg:binheap-insert).

::: {.algorithm #alg:binheap-insert}
#### Adding to a binary heap
To insert the value $v$ into a heap:

- Add $v$ to the end of the heap.
- Repeat until $v$ reaches its correct position:
    - Compare $v$ with its parent.
    - If $v$ has higher priority, swap it with the parent.

This can be translated to pseudocode quite straightforwardly:

```pseudo
function add(heap, elem):
   heap.addLast(elem)              // Add the element to end of the heap.
   pos = heap.size - 1             // This is the position of the new element.
   while pos > 0 and heap[pos] < heap[parent(pos)]:
      swap(heap, pos, parent(pos)) // Swap the element with its parent.
      pos = parent(pos)            // Move up one level in the tree.
```
:::

Notice that we do not need to compare the new element with its parent's other child, if there is one.
Before the insertion, the heap already satisfied the heap invariant, so the parent had at least as high priority as both of its children.
Therefore, if the new element has higher priority than the parent, it must also have higher priority than the other child.
On the other hand, if the new element does not have higher priority than its parent, then it is already in the correct position.
So, to restore the heap invariant after insertion, it is enough to compare the new element only with its parent as it moves upward through the heap.
This process of moving the value up the tree is often called "bubble-up", "trickle-up", "swim-up" or "sift-up".
@Fig:HeapAdd10 illustrates how the algorithm works for inserting the value 10 into the heap from @fig:HeapTreeExample.
Note that the heap is shown as a tree, but you should keep in mind that it is actually stored as an array.

![
    Inserting 10 into the example heap in @fig:HeapTreeExample.
    (a) After inserting 10, we place it at the next free position, shown here as the right child of 43.
    (b) Since 10 is smaller than its parent 43, the two elements swap positions.
    (c) The value 10 is still smaller than its new parent 12, so we swap once more.
    Now 10 has parent 8, which is smaller, so the heap property is restored.
](images/10.2-binheap-add.svg){#fig:HeapAdd10}


::: dsvis
#### Inserting 10 into the example heap
``` {.jsav-animation src="Binary/heapinsertCON.js" scripts="DataStructures/binaryheap.js" name="Heap insert Slideshow"}
```
:::

As discussed in the previous section, the height of a binary heap is *logarithmic* in its size.
Every iteration of the loop in [](#alg:binheap-insert) moves the new element upward by at most one level.
In the worst case, it moves from the last level all the way to the root, and there are at most a logarithmic number of levels.
Therefore, inserting a value into a binary heap takes $O(\log(n))$ time in the worst case.

::: dsvis
#### Exercise: Insert into a *min*-heap
```{.jsav-embedded src="Binary/heapinsertPRO.html" type="pe" name="Heap Insert Proficiency Exercise"}
```
:::

### Removing from a heap {#heaps:binheap-remove}

There is only one element you can remove from a binary heap -- the one with the highest priority.
This is always stored at the root of the heap, at index $0$ in the array.
Therefore we want to remove the root.
However, we cannot simply leave the root empty, since this would violate the requirement that the heap remains a complete binary tree.

Instead, we remove the *last* element in the array, and replace the root with it.
This preserves completeness but may violate the heap property.
The new root may now have lower priority than one or both of its children.
Therefore we compare it with its children and swap it with the one that has higher priority.
It is essential to choose the child with the highest priority --
otherwise, the heap property could still be violated after the swap.
Once the swap is performed, the element moves down the tree.
We repeat the process from the new position, until the element is in its correct place --
that is, until it has at least as high priority as both of its children, or it reaches a leaf.
At that point, the heap property is restored.
This process is often called "bubble-down", "trickle-down", "sink-down" or "sift-down",
and is specified in [](#alg:binheap-remove).

::: {.algorithm #alg:binheap-remove}
#### Removing from a binary heap
To remove the highest-priority element (the root) from a binary heap:

- Delete the last element of the heap, and replace the root with it.
- Let the new root be $v$.
- Repeat until $v$ reaches its correct position:
    - Compare $v$ with its highest-priority child.
    - If the child has higher priority, swap them.
:::

The complexity of this algorithm is logarithmic, $O(\log(n))$, for the same reason as adding an element:
Since the tree is complete, there are a logarithmic number of levels,
and the element travels downward by one level in each iteration.
In the worst case, it moves from the root all the way to a leaf.
@Fig:HeapRemove10 illustrates how the algorithm works for removing the highest-priority value
from the final heap in @fig:HeapAdd10.

![
    Removing the highest-priority element from the final heap in @fig:HeapAdd10.
    (a) We remove the last heap element, 43, and replace the root with it.
    (b) The smallest child, 10, is smaller than 43, so we swap it with the parent.
    (c) The smallest child, 12, is smaller than 43, so we swap it with the parent.
    Now 43 only has larger children, so the heap property is restored.
](images/10.2-binheap-remove.svg){#fig:HeapRemove10}

::: dsvis
#### Removing the highest-priority value from the example heap
``` {.jsav-animation src="Binary/heapmaxCON.js" scripts="DataStructures/binaryheap.js" name="Remove Max Slideshow"}
```
:::

To turn the algorithm into pseudocode we make use of a function to identify the smallest child of a node.
The implementation of this helper function, `smallestChild`, is left as an exercise --
it should return `null` if the node has no children at all.
Note that when the node only has a left child, `smallestChild` should return that child, so make sure not to look at the right child in that case.

```pseudo
function removeMin(heap):
   oldRoot = heap[0]              // Assumes the heap is not empty
   last = heap.removeLast()
   if heap.size > 0:
      heap[0] = last
      pos = 0
      child = smallestChild(heap, pos)
      while child is not null and heap[child] < heap[pos]:
         swap(heap, pos, child)            // Swap with the smallest child
         pos = child                       // Move down one level in the tree
         child = smallestChild(heap, pos)  // Find the next smallest child
   return oldRoot
```

<!--
We use a helper function to identify the smallest child of a node.
If there are no children it returns null, so that the while loop above can stop.

    smallestChild(heap, pos):
        if left(pos) >= heap.size:                   // We are at a leaf.
            return null
        else if right(pos) >= heap.size:             // There is no right child.
            return left(pos)
        else if heap[left(pos)] < heap[right(pos)]:  // The left child has higher priority.
            return left(pos)
        else:                                        // The right child has higher priority.
            return right(pos)
-->

::: note
#### Don't forget to swap the root
One common mistake is to forget to replace the root with the last heap element,
and instead try to replace the root with its smallest child.
(And then "bubble down" the hole of that child.)
This approach *does not work* because the heap must maintain the shape of a complete binary tree.
For example, if we use this idea to remove the minimum element from the final heap in @fig:HeapRemove10,
we would end up with 12 as the root, and 15 as its right child.
But 15 would not have any right child, and we no longer have a complete tree.
:::

::: dsvis
#### Exercise: Delete from a min-heap
```{.jsav-embedded src="Binary/heapremovePRO.html" type="pe" name="Heap Remove Exercise"}
```
:::

<!-- Don't include removing of arbitrary nodes
::: dsvis
#### Removing arbitrary nodes
``` {.jsav-animation src="Binary/heapremoveCON.js" scripts="DataStructures/binaryheap.js" name="Remove Any Slideshow"}
```
:::
-->

### Changing the priority of elements {#heaps:change-priority}

In some applications, the priority of an element may change over time, or we may need to remove an element other than the root.
To do this efficiently, we must first know where in the heap the element is.

The heap property does not help us find an arbitrary element.
It only guarantees that each node has at least as high priority as its children,
but it does not tell us which subtree an element is in.
So when we search for an element, we cannot tell which subtree to explore next,
and in the worst case we have to go through the whole tree, which takes $O(n)$ time.

To avoid this, we can keep an additional *map* (see @sec:ADTs:maps) that associates each element with its index in the array.
For this to work, the heap should store pairs of an element and its priority (see @sec:heaps:priorities-and-elements),
and the map should use the element alone as key, so that the key does not change when the priority changes.
Each element can then only occur once in the heap.

The map must always be up to date.
Every time two elements are swapped -- not only when changing priorities, but also in `add` and `removeMin` --
we must update the positions of both elements in the map.

Once we know the position of the element, updating or removing it is straightforward:

- To *change the priority* of an element, we change it in place and then restore the heap property.
  If the element now has higher priority than before, we bubble it up,
  and if it now has lower priority, we bubble it down.
- To *remove* an element, we replace it with the last element of the array, just as in `removeMin`.
  The moved element can have either higher or lower priority than its new neighbours,
  so we bubble it up or down, whichever is needed.

What is the complexity?
Restoring the heap property takes at most $O(\log(n))$ swaps, and each swap requires two updates of the map.
If we implement the map as a hash table (@sec:hash-tables), each map operation takes constant time on average,
so all heap operations, including changing the priority and removing an arbitrary element, stay $O(\log(n))$.
If we instead use a search tree (@sec:search-trees), each map operation takes $O(\log(n))$ time,
so all heap operations become $O(\log^2(n))$.


### Heapification {#heaps:heapify}

Sometimes we want to turn an array into a binary heap -- we want to *heapify* the array.
That is, to rearrange the elements so they form a valid heap.
One possibility is to insert them one by one into an empty heap.
Assuming that the array has $n$ elements, then building this new heap takes $O(n\log(n))$ time.

However, there is a faster *in-place* algorithm for heapification.
The idea is to treat the original array as a complete binary tree from the start --
which can be thought of as a binary heap that violates the heap property.
Now we iterate through the tree nodes in backwards order,
starting from the lowest level and moving upwards.
In each iteration we restore the heap property for that node,
and this is done by "bubbling it down" the subtree.

There are $n$ nodes and bubbling down a node is logarithmic in the worst case,
so we get the same complexity as before, $O(n\log(n))$.
However, if we analyse the behaviour in more detail we can see that
the heapify algorithm is similar to [](#ex:linear-nested-loop) in @sec:analysis-2:advanced-upper-bound,
and it actually has linear complexity, $O(n)$.

This means that it is asymptotically faster to heapify many elements in one go,
than to insert them one by one into a heap.
The difference is not huge but it is noticeable if we have a very large array.

#### Heapsort

As already mentioned in @sec:ADTs:priority-queues,
we can use a priority queue (for example a binary heap) to implement a very simple sorting algorithm:
first (1) insert all elements from the unsorted array into a min-heap,
then (2) remove each element in turn from the heap, putting it in its correct position in the original array.
This sorting algorithm has the same time complexity as Mergesort, $O(n\log(n))$,
but the algorithm presented here is a bit too slow for practical use.
However, there is another sorting algorithm which is both competitive and also in-place.
It is called *heapsort*:

1. Heapify the array in-place into a *max*-heap.
2. Repeat until the heap is exhausted:
    - Swap the first and last elements in the heap,
      decrease the heap size and bubble down the new first element.

The crucial step here is to only decrease the "virtual" heap size in step 2, we must not reduce the array size.
This means that the root element is swapped to an array cell that lies *outside* the heap.
When the heap gets smaller and smaller, the sorted tail of the array grows until the whole array is sorted.
