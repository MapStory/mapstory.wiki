This Javascript style guide references the [idiomatic.js](https://github.com/rwaldron/idiomatic.js/) guide. 

Browsers officially supported by MapStory:
- IE 9+
- FF 31+
- Chrome 52.5+

### Idiomatic Style
  - Never mix spaces and tabs.
  - When beginning a project, before you write any code, choose between soft indents (spaces) or real tabs, consider this law.
  - For readability, I always recommend setting your editor's indent size to two characters — this means two spaces or two spaces representing a real tab.
  - `if/else/for/while/try` statements always have spaces, braces and span multiple lines.

   ```
if ( condition ) {
// statements
}

while ( condition ) {
  // statements
}

for ( var i = 0; i < 100; i++ ) {
  // statements
}

// Even better:

var i,
  length = 100;

for ( i = 0; i < length; i++ ) {
  // statements
}
```
  - Use only one `var` per scope (function) or one `var` for each variable. Don't mix the two.
  ```
// Bad
var foo = "",
  bar = "";
var qux;

// Good
var foo = "";
var bar = "";
var qux;

// Also good
var foo = "",
  bar = "",
  qux;

// Also good
var // Comment on these
foo = "",
bar = "",
quux;
  ```
  - `var` statements should always be in the beginning of their respective scope (function).
  ```
// Bad
function foo() {

  // some statements here

  var bar = "",
    qux;
}

// Good
function foo() {
  var bar = "",
    qux;

  // all statements after the variables declarations.
}
  ```