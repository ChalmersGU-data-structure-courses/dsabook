
## Main takeaways and outlook {#analysis-3:takeaway}

We have seen several advanced aspects of complexity analysis: amortised complexity, complexity of recursive functions, and complexity with multiple independent size parameters.

- Amortised complexity is useful when analysing a sequence of operations, instead of each operation individually.
  Dynamic arrays have amortised constant insertion time, even though resizing the internal array takes linear time.
- There are several ways of averaging complexity, which can easily get mixed up: average-case complexity averages over possible inputs, amortised complexity over a sequence of operations, and expected complexity over random choices made by the algorithm itself.
- The structure of a recursive program determines its complexity.
  From the work in a single call, and the number and sizes of the recursive calls, we can construct a *recurrence relation*.
  Divide-and-conquer recurrences can be solved directly with the *Master theorem*.
- When the complexity depends on several independent size parameters, we keep all of them, such as $O(p + c\log(c))$.

These tools are used throughout the rest of the book.
Hash tables ([Chapter @sec:hash-tables]) rely on amortised resizing, just like dynamic arrays, and graph algorithms ([Chapter @sec:graphs]) are analysed in terms of both the number of vertices and the number of edges.

:::::: latex
\wrapQRlink[4mm]{20mm}{-4mm}{\thesectionURL}{Chapter \thechapter{} online}
\section*{Online material}
Visit the online book for further reading, interactive explanations, visualisations, extra material, and exercises.
::::::

