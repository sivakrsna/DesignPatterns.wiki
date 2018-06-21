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

**Make Meaningful Distinctions**
* Distinguish names in such a way that the reader knows what the differences offer.

**Use Pronounceable Names**
````
class DtaRcrd102 {
private Date genymdhms;
private Date modymdhms;
private final String pszqint = "102";
/* ... */
};
to
class Customer {
private Date generationTimestamp;
private Date modificationTimestamp;;
private final String recordId = "102";
/* ... */
};
````

**Use Searchable Names**
* the name e is a poor choice for any variable for which a programmer might need to search
* single-letter names can ONLY be used as local variables inside short methods
* The length of a name should correspond to the size of its scope
````
for (int j=0; j<34; j++) {
   s += (t[j]*4)/5;
}
to
int realDaysPerIdealDay = 4;
const int WORK_DAYS_PER_WEEK = 5;
int sum = 0;
for (int j=0; j < NUMBER_OF_TASKS; j++) {
   int realTaskDays = taskEstimate[j] * realDaysPerIdealDay;
   int realTaskWeeks = (realdays / WORK_DAYS_PER_WEEK);
   sum += realTaskWeeks;
}
````

**Member Prefixes**
You also don’t need to prefix member variables with m_ anymore. Your classes and functions
should be small enough that you don’t need them. And you should be using an editing
environment that highlights or colorizes members to make them distinct.
````
public class Part {
  private String m_dsc; // The textual description
   void setName(String name) {
     m_dsc = name;
   }
}
_________________________________________________
public class Part {
  String description;
  void setDescription(String description) {
    this.description = description;
  }
}
````