Executable code in HTML is currently usefull for creating html objects based on a list or many equal html elements.

## Code constructs
* for in loop
    * Like foreach loop
    * Executes the code body and adds the content of the `{list}` item to the replaceables
    * `for i, name in {names} {...}` (with counter `i`: Counting from 0 up)
    * `for name in {names} {...}` (without counter)
* for to loop
    * Like C for loop
    * Executes the code body n-times and adding i to the replaceables
    * e.g `for i = 0 to 9 {...}` (Counting from 0 to 9 exclusive)
* html
    * This statement is written to the new file
    * Can contain replace variables (e.g. {name})
    * e.g. `<p {i}>{name}</p>` (Could be body of prior for in loop)