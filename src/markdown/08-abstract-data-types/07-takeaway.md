
## Main takeaways and outlook {#ADTs:takeaway}

Using the right data structure is a vital first step towards solving almost any problem.
Abstract data types (ADTs) help us choose a suitable data structure by grouping similar operations,
separating *what* the operations do from *how* they are implemented.

When analysing your problem and the data, questions like these can help:

- Is the data frequently modified or mostly static?
- Does the order in which elements are added matter? Can the data contain duplicates?
- What modifications are performed?
  For example, adding elements, associating keys with values (`put`), or removing the oldest, newest or minimum element.
- What search operations are performed on the data?
  For example, determining membership (`contains`), finding the element at a specific position,
  finding the minimum or maximum element, or finding all elements in a range.

As an example, a sorted array is an excellent data structure for representing a static set of elements.
We sort the array once when the application starts,
and then we can perform efficient binary searches throughout the runtime of the application.
If the content of the set needs to change during execution, the situation is drastically different:
inserting a value into a sorted array takes linear time, so a different data structure is needed.

In the following chapters we introduce data structures that implement these ADTs efficiently:
binary heaps for priority queues ([Chapter @sec:heaps]),
balanced search trees for sorted sets and maps ([Chapter @sec:search-trees]),
and hash tables for sets and maps ([Chapter @sec:hash-tables]).

:::::: latex
\wrapQRlink[4mm]{20mm}{-4mm}{\thesectionURL}{Chapter \thechapter{} online}
\section*{Online material}
Visit the online book for further reading, interactive explanations, visualisations, extra material, and exercises.
::::::

