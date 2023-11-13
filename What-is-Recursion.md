![image](https://github.com/SerhiyGuivan/study/assets/15158417/e2ca2cb0-d311-490a-9f9f-6d75a1b61fdf)

**Recursion** is a fundamental programming pattern or concept present in numerous programming languages, and TypeScript (JavaScript) is not left out. This programming technique involves the creation of a function that repeatedly calls itself, each time with a reduced input, until the desired result specified in the code is achieved from the initial invocation. Recursion is a powerful tool that simplifies complex problems by breaking them down into smaller, more manageable subproblems, ultimately contributing to more elegant and concise code solutions.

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

### Examples of Recursion Use Cases

Having understood how recursion works in JavaScript in the previous section, we shall now look at some use cases of recursion. This will also enable us to have a deeper understanding of the usability of recursion.

#### Example 1: Number Countdown

Let’s assume you intend to write a program that will give a countdown of numbers in descending order, for example, from 10 down to 1. The intended output should be like 10,9,8,7,6,5,4,3,2,1.

Writing a program that will manually decrease the value at every step and time will look bulky, but recursion tends to achieve it with fewer lines of code.

Let us take a look at this code below:

```ts
function descendNum(StartNum: number) {
    console.log(StartNum);
   
    let NextNum = StartNum - 1;
   
    if (NextNum > 0) {
       
        descendNum(NextNum);
    }
   
}
 
descendNum(10);
```

Now let us dissect the above code with respect to the parts of a recursive function syntax.

```js
function descendNum(StartNum) {
    console.log(StartNum);
}
```

This code above declares the function `descendNum` which takes in the argument `StartNum` that depicts the number from which the countdown starts. This line of code also prints out the starting number.

```let NextNum = StartNum — 1;```

This line of code is the recursive call command. It declares a variable `NextNum` to be the subtraction of 1 from the starting number thereby creating the desired decrease.

```js
if (NextNum > 0) { 
    descendNum(NextNum);
}
```

This code block happens to be the base case. The decrease in value of the starting number can only pass if the `NextNum > 0` condition is met.

#### Example 2: String Reversal

Suppose you wish to rewrite a string from the last character to the first, recursion can be used to do it seamlessly. This string reversal can be handy in password encryption and the like.

Take a look at the code below:

```ts
function StringRev(text: string) {
    if (text.length == 1) {
        return text;
    }
    else {
        return text.slice(-1) + StringRev(text.slice(0, -1));
    }
}
 
StringRev(“SessionStack”) // kcatSnoisseS;
```

The output becomes `kcatSnoisseS`. Having a look at what happens in the code block as touching recursive function makeup. The `function StringRev(text)` declares the recursive function and takes in the text argument.

Then the base case is formed. It introduces the length of the string attribute as the basis for the string reversal. If the text length is equal to 1, it returns as it is else the recursive call takes effect as seen in the code below:

```ts
if (text.length == 1) {
    return text;
}
```

Next is the recursive call command which defines the string reversal task and then the function call command that triggers the function to achieve the required output as seen in the code below:

```ts
 else {
        return text.slice(-1) + StringRev(text.slice(0, -1));
    }
}
 
StringRev(“SessionStack”);
```

#### Example 3: Finding Exponential of Numbers

Suppose you wish to write a program that gives the exponential of a given number, this can be done effortlessly with recursion. See the code below:

```ts
function exponential(num: number, power: number): number {
   
    if (power == 1){
        return num;
    }
    else {
        return num * exponential(num, power - 1);
    }
}
 
exponential(3,4);
```

Here, the recursive function is declared by the `function exponential(num, power)` which receives the num and power arguments. It is as follows;

Then the base case is developed. The condition for this recursive function is that if the power is equal to 1, the program prints out the number expected to be raised to power otherwise it executes the recursive call command. The base case is as follows:

```ts
if (power == 1){
        return num;
    }
```

After this comes the recursive call which performs the actual exponential task. It is as follows:

```ts
else {
        return num * exponential(num, power - 1);
    }
}
 
exponential(3,4);
```

The` num * exponential (num, power — 1)` does the real maths. The reason for the `power — 1` argument is that in simple maths the `num` is assumed to be equal to `num` raised to the power of 1.

Therefore the recursive call as stated in the example becomes `[31 * 3(4–1)]`.

### Recursion Vs Iterators

One might wonder that most of these things can be achieved using iterators, then why use Recursion?

The answer is this:

* It has been observed that recursion is easier and simple to write than iterators.
* It is also less bulky than loops thereby making it more elegant.
* With recursion, what matters most is the condition that terminates the executive and not the number of times it has to run. But this is not sure for iterators.

Let us look at the difference between the two by looking into another example of a task performed using the two methods.

We will be writing a program that finds the sum of numbers within a given range.

**Using Loop**

```ts
function sumRange(n) {
    let sum = 0;
    for (let i = 1; i <= n; i++) {
        sum += i;
    }
    return sum;
}

sumRange(10);
```

**Using Recursion**

```ts
function sumRange(n) {
      if (n == 1) {
          return 1;
      }
      return n + sumRange(n - 1);
  }
 
  sumRange(10);
```

The output still remains the same.

### When not to use Recursion

While recursion is a great pattern for writing cleaner codes that can be easily debugged by developers, it poses some issues. For instance, recursion causes performance issues in applications. This is because of the slower algorithm.

For example, when you run programs recursively for some time, the system tends to freeze for some time or slow down when parsing data. Therefore, it’s not a good practice to use recursion in small programs as it is overkill. Instead, it is better to utilize iterators in smaller programs that don’t involve parsing large data.

### Conclusion

TypeScript (JavaScript) recursion is all about writing a cleaner and less bulky codebase yet proffering solutions to multi-threaded tasks. In javaScript, your recursive function is ready to be executed by declaring the function with the proper base case and recursive step commands.

While recursion is a recommended pattern for writing clean code because it helps us solve complex problems in a few lines of code, there is a potential cost of using recursion — it can lead to performance issues.

So if you choose to use recursion, you should closely monitor how it impacts the performance of your code and make your products provide a better experience for your users.

Even if you feel like the proper decisions have been made, it’s always necessary to verify that this is indeed true and your users have a great experience with your product.

### More about Recursion

1. [How JavaScript works: Recursion in JavaScript, What It Is, and How it is used.](https://medium.com/sessionstack-blog/how-javascript-works-recursion-in-javascript-what-it-is-and-how-it-is-used-eef3d734f20d)
1. [What is Recursion in JavaScript?](https://www.freecodecamp.org/news/recursion-in-javascript/)


