# FreeCodeCamp

## JavaScript

### Manipulate Arrays With push 

> data.push()
```js
// Example
var ourArray = ["Stimpson", "J", "cat"];
ourArray.push(["happy", "joy"]); 
// ourArray now equals ["Stimpson", "J", "cat", ["happy", "joy"]]

// Setup
var myArray = [["John", 23], ["cat", 2]];

// Only change code below this line.
myArray.push(["dog",3]);
```

#### Manipulate Arrays With pop

```js

// Example
var ourArray = [1,2,3];
var removedFromOurArray = ourArray.pop(); 
// removedFromOurArray now equals 3, and ourArray now equals [1,2]

// Setup
var myArray = [["John", 23], ["cat", 2]];

// Only change code below this line.
var removedFromMyArray = myArray.pop();
```

```js
myArray = [["John",23]]
removeFromMyArray = ["cat",2]
```

### Manipulate Arrays With shift

```js
// Example
var ourArray = ["Stimpson", "J", ["cat"]];
removedFromOurArray = ourArray.shift();
// removedFromOurArray now equals "Stimpson" and ourArray now equals ["J", ["cat"]].

// Setup
var myArray = [["John", 23], ["dog", 3]];

// Only change code below this line.
var removedFromMyArray = myArray.shift();

/*
myArray = [["dog", 3]];
removedFromMyArray = ["John",23]
*/

```

#### Manipulate Arrays With unshift 

```js
// Example
var ourArray = ["Stimpson", "J", "cat"];
ourArray.shift(); // ourArray now equals ["J", "cat"]
ourArray.unshift("Happy"); 
// ourArray now equals ["Happy", "J", "cat"]

// Setup
var myArray = [["John", 23], ["dog", 3]];
myArray.shift();

// Only change code below this line.
myArray.unshift(["Paul",35]);

//
/*
[ 'Happy', 'J', 'cat' ]
[ [ 'Paul', 35 ], [ 'dog', 3 ] ]
*/
```
### Shopping List 

```js
var myList = [["Chocolate Bar",13],["Lamud",44],["Durien",22],["Cheesebite",66],["Coke",33]];
```

### Write Reusable JavaScript with Functions

```
// Example
function ourReusableFunction() {
  console.log("Heyya, World");
}

ourReusableFunction();

// Only change code below this line
function reusableFunction(){
  console.log("Hi World");
}
reusableFunction();
```

### Passing Values to Functions with Arguments

```
// Example
function ourFunctionWithArgs(a, b) {
  console.log(a - b);
}
ourFunctionWithArgs(10, 5); // Outputs 5

// Only change code below this line.
function functionWithArgs(a,b){
  console.log(a + b);
}
functionWithArgs(4,5);

/*
5
9
*/
```

#### Global Scope and Functions

```js
// Declare your variable here
var myGlobal = 10;


function fun1() {
  // Assign 5 to oopsGlobal Here
  oopsGlobal = 5;
}

// Only change code above this line
function fun2() {
  var output = "";
  if (typeof myGlobal != "undefined") {
    output += "myGlobal: " + myGlobal;
  }
  if (typeof oopsGlobal != "undefined") {
    output += " oopsGlobal: " + oopsGlobal;
  }
  console.log(output);
}
```

#### Return a Value from a Function with Return

```

// Example
function minusSeven(num) {
  return num - 7;
}

function timesFive(val) {
  return val * 5;
}
// Only change code below this line
var an = timesFive(10);


// 50

```

#### Assignment with a Returned Value

```

// Example
var changed = 0;

function change(num) {
  return (num + 5) / 3;
}

changed = change(10);

// Setup
var processed = 0;

function processArg(num) {
  return (num + 3) / 5;
}

// Only change code below this line
processed = processArg(7);


```