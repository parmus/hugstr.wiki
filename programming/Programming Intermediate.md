### More on variables

#### Variable scope

#### Constants

#### Floating point numbers

### More control structure


#### ```do...while``` loops 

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

#### ```break``` and ```continue```

Sometimes it's useful to be interrupt a ```loop``` from inside the code block. This is exactly what ```break``` and ```continue``` is for.


