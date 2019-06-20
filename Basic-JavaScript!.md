Welcome to the javascript-1-homework wiki!
# Welcome to JS world
 ## Comments 
Comments are lines of code that JavaScript will intentionally ignore. Comments are a great way to leave notes to yourself and to other people who will later need to figure out what that code does.
**There are two ways to write comments in JavaScript:**
* _Using // will tell JavaScript to ignore the remainder of the text on the current line:_
`//this is an in-line comment`
* You can make a multi-line comment beginning with /* and ending with */: `/*this is a multi-line comment*/`
## Declare JavaScript Variables
In computer science, data is anything that is meaningful to the computer. JavaScript provides **seven** different data types which are: 
 *  undefined
*   null
*   boolean
*   string
*   symbol
*   number
*   object
Variables allow computers to store and manipulate data in a dynamic fashion. They do this by using a "label" to point to the data rather than using the data itself. Any of the seven data types may be stored in a variable.
In JavaScript, we end statements with semicolons.

Variable names can be made up of **numbers, letters, and $ or _,** _but may not contain spaces or start with a number._

__Example__:
`var myName;`
## Storing Values with the Assignment Operator
In JavaScript, you can store a value in a variable with the assignment operator.
Assignment always goes from right to left. Everything to the right of the = operator is resolved before the value is assigned to the variable to the left of the operator.

**Exaple**: `var a = 7;
var b = a;`
_This assigns 7 to var a and then resolves var b to 7 again and assigns it to var a._

## Initializing Variables with the Assignment Operator
It is common to initialize a variable to an initial value in the same line as it is declared.

**Example**: `var a = 9;`

## Understanding Uninitialized Variables
When JavaScript variables are declared, they have an initial value of undefined. If you do a mathematical operation on an undefined variable your result will be NaN which means "Not a Number". If you concatenate a string with an undefined variable, you will get a literal string of "undefined".

**Example**: `var a;
var b;
var c;` these are undefined variables

## Understanding Case Sensitivity in Variables
In JavaScript all variables and function names are case sensitive. This means that capitalization matters.

MYVAR is not the same as MyVar nor myvar. It is possible to have multiple distinct variables with the same name but different casing. It is strongly recommended that for the sake of clarity, you do not use this language feature.
_**Best Practice**_
Write variable names in JavaScript in camelCase. In camelCase, multi-word variable names have the first word in lowercase and the first letter of each subsequent word is capitalized.

**Example**: `var studlyCapVar = 10;
var properCamelCase = "A String";
var titleCaseOver = 9000;`

##  Add Two Numbers with JavaScript
The number is a data type in JavaScript which represents numeric data.
JavaScript uses the + symbol as addition operation when placed between two numbers.

**Example**: `var sum = 10 + 10;`

