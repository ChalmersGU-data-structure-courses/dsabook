
## Main takeaways and outlook {#hash-tables:takeaway}

Hash tables are perhaps the most widely used data structures in the world.
They are excellent for implementing the abstract data types set and map:
if we use a good hash function and resize the table when needed, lookups and updates take amortised average $O(1)$ time.

- Sets of integers that are valid indices of an array can be represented with $O(1)$ operations.
- With a way to handle collisions, we can generalise to sets of arbitrary integers.
  We have seen two ways of handling collisions:
    - By putting a data structure in the colliding cell, so it can store several values (separate chaining).
    - By using the next free cell after the colliding cell (open addressing with linear probing).
- If we can turn objects into integers in arbitrary but predictable ways (hashing),
  we can have any object as key in our maps and sets.
- This is fundamentally different from how we organise data in search trees:
  instead of making comparisons between values, we use arithmetic to compute where a value should be stored, and do a linear search from there.
- Unlike self-balancing search trees, hash tables are not sorted sets (@sec:ADTs:sorted-sets-and-maps).
  We cannot implement range queries efficiently on a hash set,
  and when iterating over the values of a hash set we encounter them in a seemingly random order
  (determined by the hash function, the size of the hash table, and the order in which the values were added).
- As always, it is useful to consider the invariants of the data structures we study.
  A separate chaining hash table with $k$ cells has this simple invariant:
  a key `x` can only occur in the array at index `hash(x) % k` of the table.
  This is an excellent example of how choosing the invariant is often the main difficulty in designing a data structure.
  Once the invariant is decided, the only sensible way to implement `add(x)` is to find the array where `x` should be, and add `x` to it (if it is not already there).
  The only difficult part is deciding when and how to resize the table.

In [Chapter @sec:graphs] we turn to graphs, which model connections between objects.
To represent a graph we need a map from each vertex to its edges, and this map can be implemented using a search tree or a hash table.

:::::: latex
\wrapQRlink[4mm]{20mm}{-4mm}{\thesectionURL}{Chapter \thechapter{} online}
\section*{Online material}
Visit the online book for further reading, interactive explanations, visualisations, extra material, and exercises.
::::::

