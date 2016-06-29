# Style Guide
All new contributors should read the style guide. All pull requests will be reviewed (including those from the repo owner) and correct style will be required for a merge to master. We do not intend this to be used as a way to exclude users from contributing (we love contributors!), but to keep a clean and consistent code base.

Alright, so let's jump right in.

### The Golden Rule

Unsure what style to use? Follow the style of similar code already in the code base.

Unsure what style to use and your style case seems to be some corner case not covered by previous code in the code base and isn't covered in this style guide? Use your best judgment. If your code style does not follow the guidelines, the person reviewing your pull request should point you in the right direction.

### Comments

Comments should be followed by a space and begun with a capital letter.

`// This is my comment`

In general, comments should be used to explain _why_ something is done, not how. Your code tells us how it is done.

We prefer multi-line comments to to be a succession of `//`s instead of using the `/*` and `*/` syntax.

    // This is my multiline comment, I only used it because I ran out of space
    // on one comment line

### Loops and statements

`for`, `while`, and `if` should all be followed by a space before the parenthesis.

`for (var keysIndex in keyboardKeys)`

`if (i % 2 === 0)`

When possible, we prefer using `for...in` loops over `for (var i = 0; i < length; i++)`.

Furthermore, since in Javascript the variable 'in' the iterable in a `for...in` in Javascript is just an index, we prefer to name them in such a way

`for (var keysIndex in keyboardKeys)` NOT `for (var key = 0; key < keyboardKeys.length; key++)` (or any similar style)

### Curly braces

Open curly braces (`{`) start on the same line, preceded by a space.

`function myFunction() {`

Close curly braces (`}`) end on a new line.

Always use curly braces for loops and statements, regardless if they are a one-liner or not.

### Quotes

In JavaScript files, use single quotes (`'`). In HTML files, uses double quotes (`"`).

### End of file

The end of a file should be an empty newline after the final closed curly brace.