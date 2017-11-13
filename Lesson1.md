# Lesson 1 - Define a Function
Functions (a.k.a. methods) are a critical part to programming. Functions are reusable sections of code. Rather than writing the same section of code twice, three times, or 100 times, you can write one function and simply "call" it whenever it is needed. The general rule is if you are going to use a piece of code more than twice, it's best to put it in a function or method.

Let's take a look at how to define a simple function in Python:

```python
def print_hello_world():
    print "Hello World!"
  
print_hello_world()
```

The first line defines (def) the function named "print_hello_world" and it takes no arguments (). The next line is indented 4 spaces per Python's PEP8 and defines what the function does. Most text editors and IDEs will automatically turn a "tab" into four spaces. This function is going to use the built in module `print` to print the string "Hello World!" to the console. The last line actually calls the function; without this line the function will be defined but never called.

Code Reference: [Lesson 1](https://github.com/ajackal/python_tutorials/blob/master/Lesson%201/define_a_function.py)

Below is a screenshot of the output of this code: ![Lesson 1](https://github.com/ajackal/python_tutorials/blob/master/Lesson%201/define_a_function.PNG)
