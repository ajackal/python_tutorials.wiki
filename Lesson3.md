# Functions & Basic Arithmetic
Now that we have learned to define a function and pass it an argument, let's expand on it. Now we will use some built-in math modules to add two arguments we pass to a function together. When multiple arguments are passed to a function the order and type is very important and the arguments (arg) are separated by a comma (arg1, arg2).

Let's use the following code to illustrate these key points:

```python
def some_basic_math(a, b):
	print a + b
	
some_basic_math(3, 4)
some_basic_math("hello", "world")
some_basic_math(5, "hello")
```

In the first line we define a function called `some_basic_math` and we pass it two arguments (a, b). We then add those two arguments together and print the result to the console in the next line. Finally we call the function three times with some different arguments. (see how are functions are useful? we don't need to retype that code three time, just once and then call it while passing arguments. it's even more useful with more complex code, and tab-complete, obviously.)

The first call will add two _integer_ arguments together and give us a result of 7. The second adds two _string_ arguments together to give us "helloworld". Finally the last call will throw an __Exception__ because it is trying to add an integer and a string. This will give us a `TypeError` in Python. You can only add two arguments of the same _type_.

Code Reference: [Lesson 3](https://github.com/ajackal/python_tutorials/blob/master/Lesson%203/basic_arithmetic.py)

Below is a screenshot of the output of this code: ![Lesson 3](https://github.com/ajackal/python_tutorials/blob/master/Lesson%203/basic_arithmetic.PNG)