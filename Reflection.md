Reflection

Stack Mechanics

Let’s see what happens to the stack as we recurse deeper and deeper into the function. We defined the recursive factorial function, and as we ran the program, we saw the stack grow out as the function called itself over and over again, storing in each frame the parameter (n), the local variable (fact), and the return address. We even added some print statements to the function, and what we saw as the program recursed deeper and deeper into the function was the program entering each recursive call until it reached the base case, and then we saw the stack shrink back out as the program backtracked through each of the calls and returned to its caller.

The Fibonacci function is an even more dramatic example. While factorial makes one more recursive call for each input, Fibonacci makes two recursive calls for almost every input. This means the number of function calls grows much more rapidly. Running Fibonacci(n) for n=6 produced a surprisingly larger number of stack frames.

This Stack Overflow post shows an example of an infinite recursion function that will cause a program to crash. I read this after experiencing a C crash. In the example, the function calls itself with no base case (i.e., no stop condition) and will continue to call itself indefinitely until all of the stack memory is used up. The C function example segfaults because each function call on the stack requires some memory to hold the function's parameters, local variables, and return instructions. My program had a function that was calling itself recursively with no stop condition and ran out of stack memory.

Recursion Costs

The recursion for factorial in recursion only makes one recursive call per level; the height of the recursion is linear, using less stack space than an exponentially greater number of calls for no real gain. Fibonacci makes two recursive calls for most inputs, so the total number of calls is exponential, but the maximum depth of recursion is still linear.

Recursion depth is limited in Python to avoid the C problem of stacking calls deep enough to cause a segmentation fault, but that limit can still be exceeded, and then Python raises a RecursionError instead of a “maximum depth exceeded” exception.

Function Pointers and Callbacks

Function pointers enable callbacks in programming. A function can be passed to another function. In this assignment, the function process_array() was implemented several times. It was even implemented two times with the same operations (doubling and squaring, and negating numbers). Although there is a lot of redundant code (it could be replaced by a single function, or even a switch), it has one major advantage. Only the function process_array() that does the looping needs to be called. The operations can be changed on the fly, just by changing a parameter to the function that does the looping.

Writing a GUI program means writing code for click handlers, like what happens when you click a button. This code usually takes the form of a callback: a function that some other piece of code calls when a particular event happens (like a user clicking a button). Many systems programmers find callbacks useful for writeable, composable code, and so callbacks are very common in systems programming, event-driven programming, operating systems, and libraries.