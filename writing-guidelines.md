
# Guidelines when writing the book

- Use British spelling

- Headings are *not* capitalised

- Abbreviations/acronyms: written out the first time they're mentioned (BST, ADT, etc.)

- Style: Prefer "we/us" form (instead of impersonal "one")

- Don't capitalise after a colon (standard in British English)

- Pseudocode:
    - Whitespace in function arguments: use whitespace in pseudocode block, but not inline in the text
    - Use triple-backticks instead of indented code blocks
    - Code blocks should be indented by 3 spaces, including the outer level
    - All function declarations start with the keyword "function"

- Variables in running text:
    - If we refer to a variable from a math formula, then we should use math mode ($x$)
    - If we refer to a variable from a pseudocode block, then we should use backticks (`x`)
    - Sometimes it's more unclear. For example, the same variable can be introduced in a generic algorithm description, and also in a code block. Then we should use math mode ($x$), unless we use it in a function call such as `fun(x)`.
    - Many variable names are words, and they look ugly in math mode. So we can use italics as an alternative (*varname*), because the math font is the same as the text font. But if we use it in a math formula we should use \textit instead ($x+\textit{varname}^3).

- Numbers:
    - Since the math font is the same as the text font, we don't have to put numbers in math-mode (123 and $123$ render the same)
    - Exception: captions are sans-serif, so there we must not use math-mode for numbers
    - We use comma as 1000-separator (123,456). Inside math-mode we need to put the comma in braces ($123{,}456$)

- Math operators:
    - Multiplication: When do we write $\times$, when $\cdot$ and when nothing? Most of the time we want to use $\cdot$, or nothing (if it doesn't become difficult to read). When we want to emphasize the operator itself we can use $\times$
    - In some places we want + and - to be more compact, then we can put the operator in braces ($x{+}1$). This is mainly in running text and only for very simple applications (adding/subtracting with a short number or 1-letter variable)
    - If we do + or - with long variable names, we don't have to use math-mode (*end*+*start* for addition, or for subtraction *end*--*start*).


## Markdown formatting:

- Try to write one sentence per line (use soft wrap in you editor)
    - or split lines after comma, semicolon, colon or similar (if it is a separate clause)
    - then git diffs become easier to read

- No trailing whitespace
- Every file must end with at least one newline

## VSCode settings

Check the following settings in VSCode
- Insert final newline
- Trim trailing whitespace

