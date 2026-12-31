
## Meldable heaps {#heaps:meldable-heaps}

::: TODO
- Done?
:::

Binary heaps are very compact because all elements can be stored in a single (dynamic) array.
They are also very efficient, where both adding and removing elements are logarithmic in the size of the heap.

However, there are other possible operations that we might want to do on priority queues.
One quite common is to be able to *merge* two priority queues into one,
or as it is often called, to *meld* two heaps.
Binary heaps cannot do this in a good way:
the best possible algorithm is to simply concatenate the two arrays and then *heapify* the result (see @sec:heaps:heapify).
This means that the best algorithm for melding two binary heaps is linear in their size.

If we drop the requirement that the heap is a *complete* tree, we can meld two heaps in logarithmic time instead of linear time.
The price is that we can no longer store the heap in an array, because the array representation only works for complete trees.
Instead we have to store it as a linked tree, in the same way as we did in @sec:trees:implementing-binary-trees.
This is a lot less compact than an array: for example, every node has to store pointers to its children.

Our meldable heaps will consist of tree nodes that store their value and their *rank*,
and just as for normal binary trees, the empty heap is represented by *null*.
The rank of a node is the length of the shortest path from the node down to an empty subtree.
The empty heap has rank 0, a single node has rank 1,
and in general the rank of a node is 1 + the minimum of the ranks of its children.

```pseudo
datatype HeapNode of T:
   value: T          // The value of this node
   rank:  Int        // 1 + the minimum rank of the left and right children
   left:  HeapNode   // Left child
   right: HeapNode   // Right child
```

Now, let us assume that we already have an operation `meld` that takes two heaps and melds them into a new heap.
Using this we can define the basic heap operations very easily:

- `add(value)`: Create a new heap for `value`, and meld it with the current heap.
- `getMin()`: Return the value of the root, just as in a binary heap.
- `removeMin()`: Remove the root and return its value.
  The two children are heaps themselves, so the new heap is simply the result of melding them.

So, how can we define `meld`?
This is easiest formulated as a recursive procedure, and the basic idea is like this:

- If either of the heaps are empty, return the other heap.
- Assume that the heap with the highest priority is $h_1$, and the other one is $h_2$.
- Meld one of $h_1$'s children with $h_2$ -- this is our recursive call.

The procedure will always result in a heap,
because in each step we let the highest-priority node be the parent in the resulting heap.
But the question is, which of $h_1$'s children should we use in our recursive call?
We want our procedure to stop as soon as possible, and it stops when it reaches an empty subtree.
So the best is to always meld with the child with the *lowest rank*,
because that child is the one that is closest to an empty subtree.
After the recursive call, the rank of $h_1$ may have changed, so we have to update it.
The procedure is described in [](#alg:meld-heaps).

::: {.algorithm #alg:meld-heaps}
#### Melding two heaps by lowest rank
If either of the heaps is empty (*null*), return the other heap.
Otherwise:

-   Let $h_1$ be the heap with the highest priority, and $h_2$ be the other.
    This means that $h_1.\text{value} \le h_2.\text{value}$.
-   If $h_1.\text{left}$ has lower rank than $h_1.\text{right}$,
    let $h_1.\text{left} = \mathit{meld}(h_1.\text{left}, h_2)$.
-   Otherwise,
    let $h_1.\text{right} = \mathit{meld}(h_1.\text{right}, h_2)$.
-   Set $h_1.\text{rank}$ to 1 + the minimum of the ranks of $h_1.\text{left}$ and $h_1.\text{right}$.
-   Return $h_1$.
:::

What is the time complexity of melding?
Everything in this function except for the recursive call is constant time.
Therefore the runtime is linear in the depth of the recursion.
In each recursive call, we replace $h_1$ by the child of $h_1$ with the lowest rank,
and that child has rank exactly one less than $h_1$.
So the sum of the ranks of the two heaps decreases by one in every call,
which means that the recursion depth is at most the sum of the ranks of the two heaps.

But how large can the rank of a heap be?
If a node has rank $r$, then every path from it to an empty subtree has length at least $r$,
so the first $r$ levels of the tree must be completely filled.
This means that the tree contains at least $2^r-1$ nodes.
Therefore, a heap of size $n$ has rank at most $\log_2(n+1)$, which is $O(\log(n))$.

In conclusion, the complexity of `meld` is logarithmic in the size of the resulting heap, $O(\log(n))$.
This is much better than the linear complexity of binary heaps!
One interesting thing with meldable heaps is that they behave in a fundamentally different way from binary heaps.
The trick here is to *not* strive for a balanced tree, but rather the opposite:
we want our heaps to be as unbalanced as possible -- the more unbalanced, the faster melding becomes.
@Fig:MeldableHeapExample shows the difference in structure between a binary heap and a meldable heap.

![
    How a binary heap (left) and a meldable heap (right) looks like after
    building them from the values 48, 31, 52, 16, 65, 74, and 29, in that order.
](images/10.3-meldable-vs-binheap.svg){#fig:MeldableHeapExample}

<!--
in: [48, 31, 52, 16, 65, 74, 29]
mh: (( 29:1 ( 65:1 ( 74:1 ))) 16:2 (( 52:1 ) 31:2 ( 48:1 )))
bh: [16, 31, 29, 48, 65, 74, 52]
-->


#### Other meldable heaps

The version of meldable heap that we show here is a slight simplification of the leftist heap,
and there are several other variants in common use.
The following ones all share the same basic idea as above --
to meld with one of the children of the highest-priority heap.
The difference is how they decide which of the children to meld with.

Leftist heap
:   This is almost exactly the heap we have described here.
    The only difference is that a leftist heap swaps the children whenever needed,
    so that the child with the lowest rank is always the right one.
    Then `meld` always recurses into the right child, without having to compare the ranks.

Skew heap
:   This heap doesn't use any extra information, such as height or rank or anything.
    Instead it simply *swaps* the left and right child while recursing down the heap.
    The cost of this simplicity is that the complexity analysis becomes very difficult,
    but in the end one can show that it has logarithmic *amortised* complexity.

Randomised meldable heap
:   Similar to a skew heap, this doesn't use any extra information.
    Instead it uses randomisation to decide which child to meld,
    and it has *expected* logarithmic complexity.

There are also heap data structures that do not restrict themselves to being binary trees,
but can be trees with many children, or a forest of binary trees.
All of them implement efficient versions of `meld`, and they all are very interesting to learn more about.

For example, *Binomial heaps*, *Fibonacci heaps* and *Pairing heaps* consist of a list of heaps,
with special invariants that make sure that all heap operations have logarithmic complexity.
In fact, both Fibonacci heaps and Pairing heaps have *constant* time complexity for `meld` and `add`,
but `removeMin` is amortised logarithmic in the worst case.


#### High constant factors

Most of the time, none of these meldable heaps are faster than a straightforward binary heap.
The reason for this is that binary heaps have so little overhead,
both in memory usage and the actual implementation,
so the constant factors are much smaller than for the meldable heaps.

But for some specialised algorithms, and with very large problem sizes, meldable heaps can be more efficient.
This is similar to the example with Karatsuba multiplication discussed in @sec:analysis-3:karatsuba.
Although Karatsuba's algorithm is asymptotically faster than the naive multiplication algorithm,
it is only worthwhile to use it when the numbers are very large -- several hundred digits long.
