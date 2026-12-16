I have changed main function by adding a small function and changed main function vy adding new line and editing existing one. Also, I have changed a variable name in function main.
notes.js
1. In the add command, the usage message now has an extra line: Example: notes add 'I need to buy milk'.
2. In the list command, the variable notes was renamed to notess.
3. A new greet() function prints "Hello, world!". It sits at the top level of the file, outside main().

scripts/check.js
- The blank line after the "missing file" check was replaced with console.log("PASS  notes.md exists.");.