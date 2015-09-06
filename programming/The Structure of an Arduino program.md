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


### Including the NeoPixel library





### Our first Arduino program
Let's open up our Arduino IDE on a computer.


```C++
// Include the NeoPixel library
#include <Adafruit_NeoPixel.h>

// Configure the NeoPixel library for handling our
// NeoPixel ring with 16 LEDS
Adafruit_NeoPixel LEDs = Adafruit_NeoPixel(16, 0, NEO_GRB + NEO_KHZ800);

void setup() {
  // This will initialize the NeoPixel library
  LEDs.begin();
  
  // This will turn all LEDs off
  LEDs.show();
}

void loop() {
  // Set the fight LED to bright RED
  LEDs.setPixelColor(0, LEDs.Color(255, 0, 0));
  LEDs.show();
}
```


```C++
#include <Adafruit_NeoPixel.h>

Adafruit_NeoPixel LEDs = Adafruit_NeoPixel(16, 0, NEO_GRB + NEO_KHZ800);

void setup() {
  LEDs.begin();
  LEDs.show();
}

void loop() {
  LEDs.setPixelColor(0, LEDs.Color(255, 0, 0));
  LEDs.show();
  delay(1000);

  LEDs.setPixelColor(0, LEDs.Color(0, 0, 0));
  LEDs.show();
  delay(1000);
}
```

Cool, now we have a blinking LED. Let's try to turn on another LED with another color and make them blink between them. Let's try this: 

```C++
#include <Adafruit_NeoPixel.h>

Adafruit_NeoPixel LEDs = Adafruit_NeoPixel(16, 0, NEO_GRB + NEO_KHZ800);

void setup() {
  LEDs.begin();
  LEDs.show();
}

void loop() {
  LEDs.setPixelColor(0, LEDs.Color(255, 0, 0));
  LEDs.show();
  delay(1000);

  LEDs.setPixelColor(1, LEDs.Color(0, 255, 0));
  LEDs.show();
  delay(1000);
}
```

When we run this, we might be surprised, because there is no blinking. So what happens instead?
1. The first LED turns on with bright red
2. One second later, the second LED turn on with bright green. And then they both just stay on.

This happens because ```setPixelColor()``` only *changes* the state of a single LED, while the rest of them stay exactly the same as before. So if we want the LEDs to turn off again, we have to do it explicitly. So let's update our program a bit:

```C++
#include <Adafruit_NeoPixel.h>

Adafruit_NeoPixel LEDs = Adafruit_NeoPixel(16, 0, NEO_GRB + NEO_KHZ800);

void setup() {
  LEDs.begin();
  LEDs.show();
}

void loop() {
  LEDs.setPixelColor(0, LEDs.Color(255, 0, 0));
  LEDs.setPixelColor(1, LEDs.Color(0, 0, 0));   // Turn off the second LED
  LEDs.show();
  delay(1000);

  LEDs.setPixelColor(0, LEDs.Color(0, 0, 0));   // Turn off the first LED
  LEDs.setPixelColor(1, LEDs.Color(0, 255, 0));
  LEDs.show();
  delay(1000);
}
```

This works much better. Now the first and second LEDs blinks alternating between them as we wanted them too.

### Using control structures

Now that we have basic understanding of how we can control the LEDs, let us try and use some of programming basics we learned previously. As our first exercise, let's write a program, which turns on the LEDs one by one and then turns them all off again in one go. Let's think about this problem for a second:

* Both turning on and off the LEDs sounds like a perfect use of a ```for``` loop, since we want to do update the LEDs one by one.
* Since we have 16 LEDs and they are numbered starting from 0, the last LED must by number 15. A ```for``` loop which counts from 0 to 15 looks like this: ```for(int i = 0; i < 16; i = i + 1)```
* In the first loop which turns on the LEDs, we want to see the effect after each new LED has been turned on, so we want ```LEDs.show()``` inside the loop. We also want to wait after each LED has been turned on, so we also want a ```delay()``` inside the loop.
* On the other, in the second loop we want all the LEDs to turn off at the same time, so here we want ```LEDs.show()``` outside the loop. Similarly, we want to wait after the LEDs have been turned off, but not between turned them off one by one, so we also want the ```delay()``` outside the loop.

With this in mind we can write our program:

```C++
#include <Adafruit_NeoPixel.h>

Adafruit_NeoPixel LEDs = Adafruit_NeoPixel(16, 0, NEO_GRB + NEO_KHZ800);

void setup() {
  LEDs.begin();
  LEDs.show();
}

void loop() {
  // Turn on LEDs one by one
  for(int i = 0; i < 16; i = i + 1){
    LEDs.setPixelColor(i, LEDs.Color(255, 0, 0));

    // we have the show() and delay() inside the loop, because we
    // want to see the result after each LED we turn on and then wait
    // before turning the next LED on 
    LEDs.show();
    delay(1000); 
  }

  // Turn off all LEDs in one go
  for(int i = 0; i < 16; i = i + 1){
    LEDs.setPixelColor(i, LEDs.Color(0, 0, 0));
  }
  // This time we have the show() and delay() ourside the loop, because we
  // want all the LEDs to turn off at the same time.
  LEDs.show();
  delay(1000);
}
```

This works just as we wanted it too; the LEDs turn on nicely one by one.

Next, let's try to make *chase lights*, that is turning the LEDs on one at the time, but only keeping one LED one at the time. This will have the nice effect, that it looks like the red light moves from one LED to the next.

Let us try to update our previous program to behave like a chase light.

* The first loop already turns on LEDs one by one as we want it, but to get the chase light effect we also need to turn off the previous LED, so only one LED is turned on at the time. So let's simply update loop, so when we're turning on LED number ```i```, we also turn off LED number ```i - 1```.
* Let's make the light appear to move faster by lowering the delay to 250ms.

So here's our first solution:

```C++
#include <Adafruit_NeoPixel.h>

Adafruit_NeoPixel LEDs = Adafruit_NeoPixel(16, 0, NEO_GRB + NEO_KHZ800);

void setup() {
  LEDs.begin();
  LEDs.show();
}

void loop() {
  // Turn on LEDs one by one
  for(int i = 0; i < 16; i = i + 1){
    LEDs.setPixelColor(i, LEDs.Color(255, 0, 0));
    LEDs.setPixelColor(i - 1, LEDs.Color(0, 0, 0));

    // we have the show() and delay() inside the loop, because we
    // want to see the result after each LED we turn on and then wait
    // before turning the next LED on 
    LEDs.show();
    delay(250); 
  }

  // Turn off all LEDs in one go
  for(int i = 0; i < 16; i = i + 1){
    LEDs.setPixelColor(i, LEDs.Color(0, 0, 0));
  }
  // This time we have the show() and delay() outside the loop, because we
  // want all the LEDs to turn off at the same time.
  LEDs.show();
  delay(250);
}
```

This is good first solution and *almost* looks good, except it does have one problem; after each round the nice moving light gets interrupted when all the LEDs gets turned off. What we want instead is a smooth continuous motion that just goes on and on.
Well, that should be simple to fix. The LEDs turns off because of the last loop, so let's just remove that including the ```delay()```, and try again:

```C++
#include <Adafruit_NeoPixel.h>

Adafruit_NeoPixel LEDs = Adafruit_NeoPixel(16, 0, NEO_GRB + NEO_KHZ800);

void setup() {
  LEDs.begin();
  LEDs.show();
}

void loop() {
  // Turn on LEDs one by one
  for(int i = 0; i < 16; i = i + 1){
    LEDs.setPixelColor(i, LEDs.Color(255, 0, 0));
    LEDs.setPixelColor(i - 1, LEDs.Color(0, 0, 0));

    // we have the show() and delay() inside the loop, because we
    // want to see the result after each LED we turn on and then wait
    // before turning the next LED on 
    LEDs.show();
    delay(250); 
  }
}
```
  
Removing the last loop, gives us the continuous motion that we wanted, but now we have another problem: the first round looks fine, but after the last LED has been turned on, it just stays on forever. Why does this happen now? And why didn't it happen before? Let's take a look at our program:

* When an LED stays one, it must be because it's not explicitly turned off.
* Before we moved the last loop, our program worked fine and the LED turned off. But that's obvious because the last loop turned all the LEDs off.
* So let's look at where it suppose to be turned off in the first loop. This works for all the other LEDs, except for this last one. What's so special about being last?
* Being last means that there is no next LED with a higher number. The next LED after the last, if the first LED, when the ```for``` loop starts over. The problem is that we specify the *previous* LED as the LED with number ```i - 1```. But this means that when we turn on LED number 0, then we don't turn off LED number 15 as we shouldn't, but instead try to turn off LED number -1.
* We need a way to *wrap around*, so the next LED after number 15 is number 0, and the previous LED after number 0 is number 15.

There are several ways to solve this, so let's look a few of them. Let's start with the obvious solution; using an ```if...else```:

#include <Adafruit_NeoPixel.h>

Adafruit_NeoPixel LEDs = Adafruit_NeoPixel(16, 0, NEO_GRB + NEO_KHZ800);

void setup() {
  LEDs.begin();
  LEDs.show();
}

void loop() {
  // Turn on LEDs one by one
  for(int i = 0; i < 16; i = i + 1){
    LEDs.setPixelColor(i, LEDs.Color(255, 0, 0));
    
    // With this solution we explicitly treat the first LED as a special case
    if (i == 0){
      LEDs.setPixelColor(15, LEDs.Color(0, 0, 0));
    } else {
      LEDs.setPixelColor(i - 1, LEDs.Color(0, 0, 0));
    }
      
    // we have the show() and delay() inside the loop, because we
    // want to see the result after each LED we turn on and then wait
    // before turning the next LED on 
    LEDs.show();
    delay(250); 
  }
}

This solution obviously works, but it makes the code a bit ugly and harder to read. This kind of code, where we have almost the same code in both blocks of an ```if...else``` just to handle a wrap around, is generally not the best way to solve this. So let's move on.

The next solution is simply to just turn off all the LEDs in the beginning of the loop, thus ensuring that when we then turn on a LED, it will be the only on.

```C++
#include <Adafruit_NeoPixel.h>

Adafruit_NeoPixel LEDs = Adafruit_NeoPixel(16, 0, NEO_GRB + NEO_KHZ800);

void setup() {
  LEDs.begin();
  LEDs.show();
}

// This function turns all LEDs off
void turnOffAllLEDs(){
  for (int i = 0; i < 16; i = i + 1){
    LEDs.setPixelColor(i, LEDs.Color(0, 0, 0));
  }
}

void loop() {
  // Turn on LEDs one by one
  for(int i = 0; i < 16; i = i + 1){
    turnOffAllLEDs();
    
    LEDs.setPixelColor(i, LEDs.Color(255, 0, 0));
    LEDs.show();
    delay(250); 
  }
}
```

This solution is a bit overkill, but it has the advantage that it work very well in many situation by simply giving us a clean slate no matter what the state any of the LEDs are in. Because it's generally useful we have chosen to put that code in a function, so it's easy to reuse in all parts of our program. Notice that we didn't put ```LEDs.show()``` in the function, because we don't want the LEDs to actually update too soon. That would create a weird blink.


Finally we also have an elegant solution, which use a bit of math.





