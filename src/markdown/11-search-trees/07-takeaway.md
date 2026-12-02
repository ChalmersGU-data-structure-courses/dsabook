
## Main takeaways and outlook {#search-trees:takeaway}

Self-balancing binary search trees are an excellent way of implementing sets and maps.
Both adding and searching for a value take $O(\log(n))$ time.
Since the keys are stored in order, search trees also implement sorted sets and maps,
with operations such as range queries and finding the closest key.

- Taking a familiar data structure (trees) and adding just the right invariants gives us an efficient data structure.
  For self-balancing search trees we have an ordering invariant and a balance invariant.
  Efficiently maintaining the balance invariant of, for example, AVL trees is a bit complicated, but once that is done, searching is trivial.
- A useful strategy for making modifications when we have multiple invariants:
  perform the modification in a way that preserves one invariant but breaks the other, then restore the broken invariant.
  For AVL trees, we insert as in a binary search tree and then restore the balance with rotations.
- Just like with heaps ([Chapter @sec:heaps]), the invariants offer a bit of leeway with the structure:
  there are many possible AVL trees with the same content.
  If our balance invariant was entirely rigid, say that the tree has to be complete, we could never achieve $O(\log(n))$ time for adding an element.
  We would in essence be using a sorted array, and some values would require us to rearrange the whole tree.
- If we allow more than two children per node, as in 2-3 trees and B-trees, we can keep the tree perfectly balanced.

If we don't need the keys to be ordered, sets and maps can be implemented even more efficiently.
In [Chapter @sec:hash-tables] we look at hash tables, where the basic operations take constant time on average.

:::::: latex
\wrapQRlink[4mm]{20mm}{-4mm}{\thesectionURL}{Chapter \thechapter{} online}
\section*{Online material}
Visit the online book for further reading, interactive explanations, visualisations, extra material, and exercises.
::::::

