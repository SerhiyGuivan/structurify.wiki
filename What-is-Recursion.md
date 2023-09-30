![image](https://github.com/SerhiyGuivan/study/assets/15158417/e2ca2cb0-d311-490a-9f9f-6d75a1b61fdf)

**Recursion** is a programming pattern or concept embedded in many programming languages, and TypeScript (JavaScript) is not left out. It is a feature used in creating a function that keeps calling itself but with a smaller input every consecutive time until the code’s desired result from the start is achieved.

This tends to keep a very clean slate of codes while providing solutions to multiple tasks of similar structure. A function that operates on the concept of recursion is called a recursive function.

Below, is the syntax of a recursive function:

```ts
function recursion(counter: number) {
    if (counter <= 0) { // Define your Base condition to stop recursion
        return;
    }

    // Perform some action or logic here

    // Recursive step: decrement the counter and call the function again
    recursion(counter - 1);
}

// Start the recursion with an initial counter value
recursion(5); // This will call recursion 5 times
```

As you can see, the **recursion** function calls itself within the body of the function. It will repeat calling itself until the desired output is achieved.

### Why use Recursion

One major factor that makes recursion stand out is that it gets complex tasks done in a few lines of code as opposed to when recursion is not employed. And this makes the codebase look simple and elegant thereby saving time and allowing the speedy accomplishment of jobs. While also eliminating chunky and bulky codebase.

For instance, we can write a recursive function to calculate factorial numbers as seen in the example below:

```ts
function factorial(num: number): number {
    if(num === 0){
        return 1;
    }
    return num * factorial(num-1) 
}

console.log(factorial(20));
```


Although this example can be replicated with loops, it can get challenging when it involves large data. This is because the stack is used to store variables in recursions and not in loops.

### How TypeScript (JavaScript) Recursion works

Recursion in TypeScript (JavaScript) works exactly as it does in other languages. To have a great understanding of how recursion works, let’s take a look at the makeup of the syntax of the recursive function above. There are three basic parts of that syntax that anyone writing a recursive function must provide. They are as follows:

* The Function Declaration
* The Base Case
* The Recursive Call command.

#### The Function Declaration

This is the part that declared the intended recursive function. It is done the same way the normal declaration of a new function is done in JavaScript. The declared function can take in arguments.

```js
function recursion() {
   // Perform some action or logic here
}
```

#### The Base Case

This is the foundation of every recursive function. It is the basic unit of the initial problem to be solved when the problem is broken down into smaller tasks.

It can also be viewed as the command that has the potential of terminating the recursion process if the set condition is true. Some base cases can be enveloped in an `if….else` statement.

An example is thus below:

```ts
function recursion(i: number) {
    // here is the base case
    if (i <= 0) {
        return;
    }
    // Other logic
}
```

Once the stated base condition is met, the command with the return statement is executed.

Also, without a base condition, your function exceeds the maximum call stack. You will run into the error shown below.

![image](https://github.com/SerhiyGuivan/study/assets/15158417/b48589ba-f658-443f-9994-87d86365d09a)

The Call Stack keeps track of what functions are currently running and the functions that are within them.

The Call stack has a limit. And since a recursive function without a base condition will run infinitely, it exceeds the call stack's limit.

The base condition provides a way to break out when the function gets the desired output.

#### The Recursion Call command.

This command or argument is responsible for the trigger of the recursive calls. Also, this is the command that tackles the main essence of the problem you are trying to solve. It is any generic TypeScript (JavaScript) code, which depends on what the developer aims to achieve.

When all these are put in place, you can now call the function to execute using the recursion() function. The full recursive function now looks like this;

```ts
function recursion(i: number) {
    // Here is the base case
    if (i <= 0) {
        return;
    }
     
    console.log(`My current number is ${i}`);
    
    // Here is the Recursion Call command.
    recursion(i-1); 
}

recursion(5)
```



