
## Main takeaways and outlook {#trees:takeaway}

This chapter has introduced the concept of trees, their core terminology, and a few ways of representing them as data structures.
Trees are very versatile, and there are many kinds of tree structures.
The binary tree is a special case where every node has at most two children.
In a manner of speaking, linked lists (@sec:sequences:linked-lists) are "unary trees": trees where every node has a single child.

- It is vital to understand the recursive nature of trees: a tree is a root node together with zero or more subtrees, which are trees themselves.
  Depending on context, the word "node" may refer either to a single object or to the subtree rooted at it.
- We make heavy use of the definitions from this chapter, so make sure you understand them before proceeding:
  root and leaves; child, parent and sibling nodes; paths, ancestors and descendants;
  balance, height, level and size; depth- and breadth-first traversals; and binary and general trees.

Much like we have seen with arrays, we will use trees with various invariants to design new data structures:
heaps for priority queues ([Chapter @sec:heaps]) and search trees for sorted sets and maps ([Chapter @sec:search-trees]).
Parent-pointer trees come back in [Chapter @sec:graphs], where Kruskal's algorithm uses disjoint sets.

:::::: latex
\wrapQRlink[4mm]{20mm}{-4mm}{\thesectionURL}{Chapter \thechapter{} online}
\section*{Online material}
Visit the online book for further reading, interactive explanations, visualisations, extra material, and exercises.
::::::

