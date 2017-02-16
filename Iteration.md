We are going to introduce to new concepts: _iteration_ and _variables_.

Iteration is required to perform a similar operation multiple times. Iteration requires variables for values that change for each iteration.

Iteration is performed using _loops_. Most programming languages have several styles of loops. The most common is the `for` loop.

## For loop

Here is a typical `for` loop:

    for (var i = 0; i < 10; i++) {
        ellipse(56, 46, 55, 55);
    }

The above loop executes the ellipse() function 10 times.

For loops consist of 4 sections, shown here:

    for (initialisation; comparison; increment) {
        body
    }

## Initialisation

A loop requires a variable to keep track of how many times we have executed the loop. Let's quickly talk about variables...

## Variables

When programs run they often need to store data temporarily and access it again later. For example, on shopping website, the website needs to store your username so that it is displayed on every page. It doesn't store it permanently on the hard drive, it is stored in RAM, short term memory. When a program stores things in RAM it uses variables to do so. Variables are so common they have many uses and are used prolifically in programming.

To store some data we need to indicate that we want to create a variable and give it a name.

In JavaScript the syntax for creating a variable is the `var` keyword followed by the variable name. Some examples of variables we can create:

    var name;
    var i;
    var time;
    var sum;
    var creditCard;

_Variable names_ must conform to a specific syntax. There are same basic rules to follow:

* Variable names can't start with a number
* They can't contain spaces
* They can contain an underscore _ or a $ but no other punctuation

Since spaces are not permitted in names we can use an underscore or capitalisation. For example:

    var creditCard;
    var credit_card;

Names in JavaScript typically begin with a lowercase character. Uppercase characters are permitted, however this is the common style and it is best to remain consistent.

## Assigning values to a variable

Now that we have a named variable we can put a value in it. To assign a value we use the `=` operator. The variable name goes on the left and the value goes on the right, e.g.:

    age = 5;
    i = 0;
    creditCard = 5552555255525552;

Note that we can assign a value at the same time as we _declare_ the variable:

    var age = 5;

## Back to Initialisation

In our loop we need a counter variable. You can call it whatever you like. Often the letter `i` is used. However you could also use the variable name `count`.

