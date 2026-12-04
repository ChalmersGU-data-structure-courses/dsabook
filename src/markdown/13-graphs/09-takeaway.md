
## Main takeaways and outlook {#graphs:takeaway}

Graphs are different from the other data structures presented in this book.
Rather than a collection of values that can be accessed and modified in particular ways,
graphs are used to model relationships between data items.
There are also many similar graphs with small variations,
notably weighted and undirected graphs, which makes formulating a universal abstract data type for graphs difficult.

- Graphs have a wide range of applications.
  Many seemingly unrelated real-world problems can be modelled as graph problems.
- These problems in turn can often be solved by one of a handful of very similar graph traversal algorithms,
  that mainly differ in which abstract data type is used to store the *agenda* of edges that should be processed:
  a stack for depth-first search, a queue for breadth-first search,
  and a priority queue for Dijkstra's and Prim's algorithms.
- The efficiency of graph algorithms depends on the data structures we choose.
  With a hash table as the visitation set, BFS and DFS take $O(E)$ time,
  and with a binary heap as the agenda, Dijkstra's and Prim's algorithms take $O(E\log(E))$ time.
  Kruskal's algorithm also takes $O(E\log(E))$ time, if we use a disjoint set to detect cycles.

Throughout this book we have seen how algorithms and data structures intertwine:
each relies on the other to be efficient.
Graph algorithms bring many of these ideas together, demonstrating how general algorithms can solve a wide range of problems,
and how the choice of data structures can make those solutions efficient.

:::::: latex
\wrapQRlink[4mm]{20mm}{-4mm}{\thesectionURL}{Chapter \thechapter{} online}
\section*{Online material}
Visit the online book for further reading, interactive explanations, visualisations, extra material, and exercises.
::::::

