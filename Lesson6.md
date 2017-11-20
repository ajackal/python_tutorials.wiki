# Exception Handling:
Often you write a section of code and only test it with limited scenarios. It is impossible to predict everything that could happen when running your code, and sometimes things don't go right. By default, if Python runs into something that it doesn't know how to handle, it will _throw an exception_ and exit the program. Let's take the last program we wrote to determine if a number is odd or even. If we enter whole numbers the built-in `int` function can automatically convert convert it from a `str` (string) variable type to an integer no problem. But what happens if we don't give it a whole number? Let's see:

![Oh no! An Exception has been thrown!](https://github.com/ajackal/python_tutorials/blob/master/Lesson%206/exception_thrown.JPG)

As we can see in the screenshot above, the Python interpreter doesn't like it when we give it a decimal. It throws a `ValueError` which is a type of built-in Exception in Python. We can use this Exception to do more research on what is went wrong: [Python 2.7 Documentation: Built-in Exceptions](https://docs.python.org/2/library/exceptions.html)

Reading the section on `ValueError` it says that the right type is give (we gave it a `str` like it wanted) but is in inappropriate value (its a decimal, not a whole number). That helps understand a bit of what is going on, but how do we _handle the exception_ so the program keeps running?

To handle the Exception we add in a `try\except:` clause. Let's add this section to our code:

```python
def check_even_or_odd():
	x = raw_input("Input a number: ")

	try:
		if int(x) % 2 == 0:
			print "The number is even!"
		else:
			print "The number is odd!"
	except ValueError:
		print "Input must be an integer!"
```

Now when we input something that the `int()` function doesn't like it prints an error message and exits gracefully. You could call the function again in the `except` block to restart the program if an Exception is thrown. This is called _recursion_ and is a pillar of modern programming. We will cover that more in a later lesson. If you are feeling adventurous, give it a try!

Here is a screenshot of the Exception being handled properly: ![Lesson 6](https://github.com/ajackal/python_tutorials/blob/master/Lesson%206/exception_handling.JPG)