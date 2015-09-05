



Introduction to Arduino programming
-----------------------------------


### The basics of Arduino programming

The programming language used to program the Arduino microcomputer is based on a very old and well-known computer language called **C++**, however the Arduino language is much smaller and easier to use. We will return to the relationship between C++ and the Arduino laungage in the end of this chapter, but for now you don't have to worry about C++ at all.

The entire Arduino language is documented in a nice [Language Reference](https://www.arduino.cc/en/Reference/HomePage) reference on the Arduino website. However you don't need to know all of the Arduino language to work with the Hugstr project, so in the following sections we will introduce just the small subset that you need. Let's get started with an examples:

```C++
2 + 2;
40 / 10;
```

An Arduino program is composed from a number of *expressions* separated ```;```. The program above is a rather boring program, which will calculate the two mathematical expressions, but do absolutely nothing with the results; they will simply just be thrown away.

#### Comments

An Arduino program can also contain *comments*, which are blocks of texts, which the computer will ignore.

```C++
// This is a comment
2 + 2; // This is also a comment
40 / 10;
/* This is a multiline comment
   spanning multiple lines */
```

The program above contains 3 comments, but as they are *completely* ignored by the computer, this program will do exactly the same as the previous one.

Comments are very useful for leaving bits of documentation in the your program, e.g. for explaining a particular difficult part or for leaving information about who wrote the program.
The Arduino language supports two types of comments.

* Single-line comments begins with ```//``` and spans to the end of the line.
* Multi-line comments begins with ```/*``` and ends with ```*/```. Everything in between will be ignored by the computer.

#### Spaces, new lines and code style

Notice that Arduino expressions are separated with ```;```, but the above programs also contains new lines, so each expression is on it's own line. This is only done to make the program more readable to humans, and is completely unnecessary for the computer. So are the spaces around the *mathematical operators* (```+``` and ```/```). We could also have written the above program completely without these extra newlines and spaces like so:

```C++
2+2;40/10;
```

However this is very difficult for us humans to read, so we add extra spaces and new lines to *shape* the program for our readability.

In the rest of this document, we will stick with the convention of having a new line after each ```;```, so we only get one expression per line. And we will always have spaces around mathematical operators.

#### A first look at variables

So far our example programs have been rather useless, because the results from the mathematical expressions have just been thrown away and forgotten. To be able to remember things we use *variables*. We can think of a variable as bucket in which we can store same data, so we can use it later in the same program. For example, a computer game can have a variable to remember how many points you have scored.

In the Arduino language a variable has to *declared*, which means we have to tell the computer what name we want to have for our variable, and what kind of data we would like to store in it; what we call the *data type*. Let's not worry about data types right now and just stick with using numbers, specifically *integers*. We will return to data types later on.

Let's look at an example:

```C++
int a;
int b;
int c;

a = 2 + 2;    // a will now contain 4
b = 40 / 10;  // b will now contain 4 
c = a + b;    // c will now contain 8
```

This program will create 3 *variables* named ```a```, ```b``` and ```c```. The *int* in front of the variable tells the computer that we want variables for storing an *integers*. Once we've declared a variable we can start using it. We can store a value in the variable using ```=```.
Notice that the computer program will be run line by line, and so when a variable is being used in an expression, it will be the value that the variable contain *at the time*. Here's an example:

```C++
int a;
int b;

a = 2;      // a will now contain 2
b = a + 3;  // b will now contain 5, because a contained 2 at the time
a = 6;      // a will now contain 6, but b will still contain 5
b = b * 2;  // b will now contain 10
```

Notice in the last line that a variable can be used on both sides of ```=``` in an expression. This is because the value is first calculated on the right side and then it's assigned on the left.

Variables can also be *initialized* as part of their declaration, which basically just mean that we put some data into them right away. The previous program could also have been written as:

```C++
int a = 2;      // a is initialized to 2
int b = a + 3;  // b is initialized to 5, because a contained 2 at the time

a = 6;          // a will now contain 6, but b will still contain 5
b = b * 2;      // b will now contain 10
```

### Control structures

So far our programs have only consisted of very simple expressions, which have been executed one-by-one. But what if we want the program to do something different depending on the situation, e.g. depending on the value of a variable? This is what *control structures* are for.
Look back at our recipe for boiling eggs in the very first section. Those *If*...*then* and *while*...*do* structures we add, those are control structures.

The Arduino language have a number of different control structures, which are all documented in the [Arduino Language Reference](https://www.arduino.cc/en/Reference/HomePage). In this tutorial we will just look at a few simple ones.

#### Conditions and comparisons

Before we start talking about the specific control structures, we need to talk a bit about *conditions*.

A condition is simply an expression, which is either *true* or *false*. Here are some examples:

```C++
int a = 2;
int b = 1;

a > b;      // This is true, because 2 is indeed greater than 1
b = b + 2;  // b now contain 3
a > b;      // This is now false, because 2 is not greater than 3
```

A condition in the Arduino language is *almost* always a comparison of something, and ```>``` is known as a *comparison operator*. The Arduino language contain a number of different comparison operators:

Operator | Example      | Meaning
---------|--------------|------------------------
```>```  | ```a > b```  | a is greater than b
```<```  | ```a < b```  | a is less than b
```>=``` | ```a >= b``` | a is greater than or equal to b
```<=``` | ```a <= b``` | a is less than or equal to b
```==``` | ```a == b``` | a is equal to b
```!=``` | ```a != b``` | a is not equal to b

Notice that ```=``` and ```==``` are two different things. ```=``` is the *assignment operator*, which is used to put data into a variable. ```==``` is the *equal comparison operator*, which compares is two things have the same value.

Sometimes we want to combine several comparisons to a more complex condition, which we will discuss a later in this tutorial.





#### ```if``` and ```if...else```

```if``` is the simplest of the control structures, and it works pretty much exactly the *if...then* in the egg boiling recipe. Let's look at an example

```C++
int a = 1;
int b = 0;

if (a < 10) {  // The condition here is "is a less than 10"
	// The code will run, because the condition is true
	a = a + 1;
}

if (b > 10) {  // The condition here is "is b greater then 10"
	// This code will not run, because the condition is false
	b = b + 1;
}
```

Here's two things to notice:
* The condition is surrounded with ```()``` (known as *parenthesis*).
* The *code block* to be run, if the condition is true, is surrounded with ```{}``` (known as *square brackets*). We can have as many expressions here as we like.

```if...else``` is a very closely related control structure, which does exactly the same as ```if``` except it also have a code block for when the condition is false:

```C++
int a = 1;

if (a > 10) {  // The condition here is "is a greater than 10"
	a = 0;
} else {
	// This code block will run, because the condition is false
	a = a + 1;
}
```

#### ```while``` loops

A *condition loop* is code block, which is repeated over and over again, while or until some condition is true. The simplest conditional loop is the ```while``` loop, which does exactly the same as the *while* in the egg boiling recipe. Let's look at an example:

```C++
int a = 0;
int b = 2;

while (a < 2) {
	// This code block will repeat as long as the condition is true
	a = a + 1;
	b = b * 2;
}

// Can you guess what b is now?
```

Just as with ```if``` the condition is surrounded with ```()``` and the code block with ```{}```. Let's explain what this code does:
* First ```a``` and ```b``` are declared and ```a``` is initialized to 0
* When we enter the loop, the condition is checked, in this case is ```a``` less than 2. As ```a``` currently contains the value 0, the condition is true
* Because the condition is true, the code block is run, which will add 1 to the currently value of ```a```. So now ```a``` contains the value 1. The code block also doubles the value of ```b``` to 4.
* When the code block is done, the program loops back and checks the condition yet again. It is still true, because 1 is less than 2.
* The code block is run once again, this time incrementing ```a``` to 2 and doubling ```b``` to 8.
* This time when the condition is checked, it is false, because 2 is not less than 2. Because the condition is false, the code block is not run, and the program jump to whatever is after the loop. So by the end of the loop, ```b``` will contain the value 4.



#### ```for``` loops

A *loop* is a code block, which will be repeated over and over again. Loops come 




#### ```break``` and ```continue```




### Setting up your Arduino programming environment

### The structure of an Arduino program

```C++
void setup() {
  // put your setup code here, to run once:
}

void loop() {
  // put your main code here, to run repeatedly:
}
```

### Our first Arduino program


'''
int a = 2;
int b = 10;
float c = 4.5;

void setup() {
  // put your setup code here, to run once:
}

void loop() {
  // put your main code here, to run repeatedly:
}
'''


### Simple math

'''
void setup() {
  // put your setup code here, to run once:
}

void loop() {
  // put your main code here, to run repeatedly:
}
'''





### Functions


### More control structure

```do...while``` is a very closely related control structure, which does the same as ```while``` except that the condition is checked *after* the code block has been run, where ```while``` checks the condition *before*. This little difference means that the code block will always run at least once, while it might never run with a ```while``` loop. Here's an example showing the difference:

```C++
int a = 5;

while (a > 10) {
	// This code block will never run, because the condition is false the first time it's checked
}

do {
	// This code block will run once, but then the loop is exited, because the condition is false
} while (a > 10);
```

So when do you need which?


### Putting it all together

### Constants and defines

### Including code from files and libraries

The hug sensor
--------------
### A quick introduction to eletricity and resistance
