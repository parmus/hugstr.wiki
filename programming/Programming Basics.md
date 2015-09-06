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

This program will create 3 *variables* named ```a```, ```b``` and ```c```. The *int* in front of the variable tells the computer that we want variables for storing *integers*. Once we've declared a variable we can start using it. We can store a value in the variable using ```=```.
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

#### A little bit of math

Now that we know how to make integer variables, let us consider what we can do with an integer. We have actually already seen two different things; adding integer with ```+``` and multiplying numbers with ```*```. These are called *Arithmetic Operators* and the Arduino language have a few more:

Operator | Meaning     | Example
----------------------------------------------------
```+```  | Addition    | ```2 + 2``` will give us 4
```-```  | Subtraction | ```4 - 2``` will give us 2
```*```  | Multiple    | ```2 * 3``` will give us 6
```/```  | Division    | ```9 / 4``` will give us 2
```%```  | Modulo      | ```9 % 4``` will give us 1

The first three operators does exactly what you expect from math class; but what's up the last two?
* When we divide two integers the result has to be an integer too, so division will give us the nearest integer. Think of it like this; if we have ```9``` apples and want to divide them in piles with 4 in each pile, how many *whole piles* would be have apples for. The answer is 2 piles, though it does leave us with 1 apple; this is what is called the *remainer* and that is what the modulo operator is for.
* The modulo operator ```%``` give us what is left over, if we do an integer division; e.g. if we have ```9``` apples and want to divide them in piles with 4 in each pile, how many apples will we have left, which didn't go in a pile.

The modulo operator is surprisingly useful in computer programs, e.g. ```a % b``` will be 0, if ```a``` is *divisible* with ```b```.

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
	b = b * 2;
	a = a + 1;
}

// Can you guess what b is now?
```

Just as with ```if``` the condition is surrounded with ```()``` and the code block with ```{}```. Let's explain what this code does:
* First ```a``` and ```b``` are declared and ```a``` is initialized to 0
* When we enter the loop, the condition is checked, in this case is ```a``` less than 2. As ```a``` currently contains the value 0, the condition is true
* Because the condition is true, the code block is run, which will add 1 to the currently value of ```a```. So now ```a``` contains the value 1. The code block also doubles the value of ```b``` to 4.
* When the code block is done, the program loops back and checks the condition yet again. It is still true, because 1 is less than 2.
* The code block is run once again, this time incrementing ```a``` to 2 and doubling ```b``` to 8.
* This time when the condition is checked, it is false, because 2 is not less than 2. Because the condition is false, the code block is not run, and the program jump to whatever is after the loop. So by the end of the loop, ```b``` will contain the value 8.

#### ```for``` loops

Looking at the ```while``` loop example above, we can notice a pattern:
* Before the loop we initialize a variable to use in the condition.
* Then we use this variable in the condition
* Inside the code block we update the variable, in this case by incrementing the value by one

This pattern is so common, that it has it's own control structure, which puts these steps together, so it's easier to read the connection; the ```for``` loop. Let's rewrite the ```while``` loop example using ```for``` loop instead:

```C++
int b = 2;

// Format: for (initialization; condition; update)
for (int a = 0; a < 2; a = a + 1) {
	// This code block will repeat as long as the condition is true
	b = b * 2;
}
```

The ```for``` loop has three parts separated with ```;```.
* The first part is the initialization. Here we declare and initialize ```a```.
* The second part is the condition. This one is exactly the same as in the ```while``` loop.
* The third part is the update step, which is run *after* every run of the code block

So what's the difference between ```for``` and ```while```? For the computer, not much actually. In this case, the ```for``` loops is just another way of writing a loop, that could just as easily have been a ```while```. However for us humans there are the big difference in that the initialization, condition and update are collection in one place, which makes it easier to read and understand how the loop will behave. In this case it's easy to ready in just one line that this loop will repeat while incrementing ```a``` starting from 0. In fact the most common use of ```for``` loop is specifically for counting and repeat something a specific number of times.

### Functions

Let's return to our boiling egg recipe for a second and imagine that this recipe was part of cookbook, which also contained a recipe for a salad with boiled eggs. Would such a recipe also contain the same instructions on how to boil an egg? No, that recipe would simply state "Boil 4 eggs" or even just include "4 boiled eggs" in the list of incredients, and then you can look back to the eggs boiling recipe yourself.

In a sense this is *recipe reuse*; one recipe tells you how to boil eggs, and then the other recipies can simply reference this recipe, whenever they include boiled eggs.

We can reuse code in much the same way by putting it in a *function* and then just *calling* this function, whenever we need it. In a sense, we can think of a function as a code block, which we give a name, so we can easily reuse it elsewhere and multiple times in our program.
 
Let's start with an example problem: we want to multiply all numbers from 1 to 10 and store the result in one variable, and then multiply all numbers from 1 to 20 and store the result in another variable. One way of doing it could look like this:
 
```C++
int a = 0;
int b = 0;

for (int i = 1; i <= 10; i = i + 1){
  a = a + i;
}

for (int i = 1; i <= 20; i = i + 1){
  b = b + i;
}
```

The above program gets the job done, but much of the code is almost the same, because we're basically solving the same problem twice. Also, for anyone reading the code, it can be hard to spot that those two loops are solving the same problem.

Let's instead wrap the repeated code in a function and just call the function twice:
 
```C++
// This is our function
int my_func(int up_to){
  int result = 0;
  
  // Notice that we use the up_to variable in the condition
  for (int i = 1; i <= up_to; i = i + 1){  
    result = result + i;
  }
  
  return result;  // This is where we return the result
}


int a = my_func(10);
int b = my_func(20);
```

A few things to notice:
* A function has to be declared in much the same way as a variable. The *int* in the beginning of the declaration is the data type, which this function returns. So far we've only been looking at integers, so we'll stick with integer functions, just as we stick with integer variables.
* After the data type comes the name of the function. You can call your function anything, but it's a good practice to give your function a name, which explain what it does.
* After the function name comes *parameter declaration* surrounded by ```()```. These are variables, which are used to carry some data from where you're calling the function into function code block. This allows us to change the behavior of what the function does from the outside, in this case, how far to count when adding numbers. Just like with the function name, it's a good practice to give your variables good names that explain what they do.
* Inside the code block we declare a variable named ```result```. We use this to store our result, while we calculate it. In the first example, we calculated the result directly in ```a``` and ```b```, but the function doesn't know where you want to do with the result at each call, so instead the function stores it in it's own variable.
* In the end of the function code block, we return to where ever the function is being called from.
* Finally, in the end of program, we call our new function twice and stores the results in ```a``` and ```b```. The value that we provide within the ```()``` gets assigned to the ```up_to``` variable for that call.


### Putting it all together
