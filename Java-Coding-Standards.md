### Naming Conventions

Proper naming standards should be followed while naming any variables and functions. 
* Should not contain numbers
* Should not contain underscores( _ ),hyphens( - ) 
* Should be meaningful and simple

**Variables**
```
Correct: columnCount,tempList
Incorrect: column_count, ColumnCount,Temp_List,columnCount1
```

**Functions**
```
Correct: myFunction,getData,readValue
Incorrect: MyFunction, getDataasarray,getData1,Readvalue,readvalue
```


### Conditions

Nested if conditions should not be used, and such nested conditions should be merged. Also, in case of multiple if conditions, switch case should be used to reduce complexity.
```java
Incorrect: 
if (condition1) {
    if (condition2) {
      statement; 
    }
}

Correct:
if(condition1 && condition2) {
   statement;
}
```


### Exceptions

* Specific exceptions should always be specified in the catch block
* Generic exceptions should be avoided


### Working with String arrays

Change the default setter function for String array to include a null condition check
```java
 A sample string array 'factors' is declared below- 
    String[] factors = {"factor1","factor2","factor3"};

    The default setter function would be -
    public void setFactors(String[] factors) {
         this.factors = factors
    }

    This default function should be changed to -
    public void setFactors(String[] tempFactors) {
          if(tempFactors == null) {
               this.factors = new String[0];
          } else {
                this.factors = Arrays.copyOf(tempfactors,tempfactors.length);
          }
    }
```


### Loading external properties

External properties files should be loaded once during server startup using @PropertySource annotation. This ensures that properties are not loaded multiple times and reduces computational overhead
```java
@PropertySource("classpath:/file.properties")
public class myClass {
 .....
}
```


### Using String Literal

String literals should be used to replace commonly used strings values with the literals. These variables should be used in multiple places instead of using the value
```java
String cValue = "value";
String cProperty = "property";
```


### Checking for nulls

* Values passed between different classes should be checked for nulls and appropriate actions should be taken
* For array parameters passed to methods, null check should be done for the first element of the array
* While checking for null condition, specify null at the beginning of the condition
```java
if(null != myObj){
 .....
}
```


### String Comparisons
While comparing string with a variable, specify the string at the beginning of the equal condition
```java
if("value".equals(myObj)){
 .....
}
```

### Checking for arithmetic exceptions
* While performing arithmetic calculations, check if the divisor is 0. If yes, then set appropriate actions to avoid any arithmetic exceptions
* Ensure that all variables which store numbers are declared using a common datatype. If not, take care while type casting different variables


### Using constant class
* Use a separate constant class for declaring variables which store constant values used at multiple locations
* This reduces code redundancy and also helps in centralizing the variable values to once class


### Other tips
* Use separate folders for writing any testing codes. Keep this testing code independent from the bulk of development code
* Do not have additional blank lines in the code
* Remove any unused and unnecessary variables,files from the code
* Remove unnecessary comments from the code
* Do not create complex methods. Break down complex methods into multiple simpler methods
* Include retry logic for database queries to allow for multiple tries in case of any exceptions
* Use Logger (log4j) instead of System.out.print for checking for any intermediate steps







