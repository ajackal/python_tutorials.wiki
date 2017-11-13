# Lesson 2 - Passing an Argument
In the first lesson we learned to define a function. Functions become even more useful when we can pass them _arguments_ or _variables_. This makes functions more versatile and allows us to manipulate how a function works based on what arguments we pass it.

Let's take a look at an example using our previous function. We can repeat its output based on an argument that we pass to the function:

```python
def print_hello_world(x):
	print "Hello World!\n" * x
	
print_hello_world(3)
```

The output of this function will print "Hello World" and a new line `\n` the number of based on the argument "x" that we pass; in this case, three times.

Code Reference: [Lesson 2](https://github.com/ajackal/python_tutorials/blob/master/Lesson%202/passing_an_argument.py)

Below is a screenshot of the output of this code: ![Lesson 2](https://github.com/ajackal/python_tutorials/blob/master/Lesson%202/passing_an_argument.PNG)