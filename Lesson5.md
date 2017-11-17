# If-Else: Statements
Another extremely important piece of logic is the if-else statement. It executes a piece of code if a condition is met, and if it is not met, it executes a different piece of code. The if-else statement will probably be the most used piece of logic in any program that you will write. Here is an example of an if-else statement that determines if a number provided by the user is even or odd.

```python
def check_even_or_odd():
	x = raw_input("Input a number: ")

	if int(x) % 2 == 0:
		print "The number is even!"
	else:
		print "The number is odd!"
		
check_even_or_odd()
```

This code takes the `raw_input` from the user and assigns it to the variable `x`. It then checks the condition to see if `x` is odd or even. The modulus operator `%` is used to compare the remainder of a division operation. In this case, the "if" statement is saying if the remainder of `x divided by 2` is equal to zero, then `x` is even. Otherwise, the number is odd. Simple right?!

## Oh Wait!
What's that `int()` thing in there? The `raw_input` function automatically assigns the type `string` to the variable. In order for us to be able to preform a math operation on `x` we will need to first convert it's type to an integer. We can do it by simply by passing the variable to the `int()` function. Remember in [[Lesson 3|Lesson3]] we learned that you can't add a `string` and an `int`? Same thing goes for other math operations. `String` and `int` or integer are two different types of variables. We will learn more about other types of variables in future lessons.

Code Reference: [Lesson 4](https://github.com/ajackal/python_tutorials/blob/master/Lesson%205/if_else_statements.py)

Here is a screenshot of the output: ![Lesson 4](https://github.com/ajackal/python_tutorials/blob/master/Lesson%205/if_else_statements.PNG)