### simple code:
* Clean code can be read, and enhanced by a developer other than its original author.
* It has unit and acceptance tests. It has meaningful names.
* It has minimal dependencies, which are explicitly defined, and provides a clear and minimal API.
* Contains no duplication;
* Expresses all the design ideas that are in the system;
* Minimizes the number of entities such as classes, methods, functions, and the like
* The code has to be kept clean over time
* making it easy to read actually makes it easier to write.

## Meaningful Names
* Choosing good names takes time but saves more than it takes. So take care with your names and change them when you find better ones.
````
int elapsedTimeInDays;
int daysSinceCreation;
int daysSinceModification;
````
* Choosing names that reveal intent can make it much easier to understand and change code.

👍  the zeroth subscript is the location of a status value and that a status value of 4 means “flagged.” Just
by giving these concepts names we can improve the code considerably
````
if (x[0] == 4)
list1.add(x);

if (cell[STATUS_VALUE] == FLAGGED)
flaggedCells.add(cell);
````
* Programmers must avoid leaving false clues that obscure the meaning of code. We should avoid words whose entrenched meanings vary from our intended meaning. For example, hp, aix, and sco would be poor variable names because they are the names of Unix platforms
or variants.
* **Make MeaningfulDistinctions**