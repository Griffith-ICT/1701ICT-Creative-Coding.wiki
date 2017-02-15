## Syntax

I could ask you the following:

`Could you get some milk`

`Pick up the milk from the store`

The two statements mean basically the same thing, however they use different words and different ordering of words. This is the _syntax_ of the sentence. What the sentence _means_ is the _semantics_ of the sentence.

Computer scientists could make programming languages just as flexible, but they don't, they have very strict rules where there is very little variation in how you type the instructions, and if one character is incorrect it will most likely generate an error.

## Function syntax

We mentioned function syntax last week. For example the setup() function:

    function setup()
    {
    }

We don't need to know too much about function syntax at the moment except that we need to type the setup and draw functions as they are. One slight variation you might see is that some people like to put the open curly brace { at the end of the line instead of the next line:

    function setup() {
    }

## Syntax Errors

If the syntax is not correct we will get an error. The p5.js Web Editor will highlight using orange in the left gutter if there is an error. For example if I delete the opening curly brace from the draw() function and hover over the orange highlight in the gutter it will display the error:

![](https://github.com/Griffith-ICT/1701ICT-Creative-Coding/blob/master/Screenshots/Web%20Editor%20-%20Syntax%20Error.png)

Unfortunately in this case the error is not all that understandable! That unfortunately is not uncommon with syntax errors but at least it gives the location of the error (some error messages are better).

## Calling Functions

setup() and draw() are functions we created (although we have to call them setup and draw as p5.js will be calling them).

p5.js provides a whole library of functions we can _call_ or _execute_ to do things for us. Last week we looked at the createCanvas() and background() functions which set the canvas size in pixels and set the background colour respectively.

Calling a function is simpler 
