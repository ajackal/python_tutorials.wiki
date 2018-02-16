# Variables

Variables are one of the core building blocks of programming. Each programming language handles variables a little different. Some you have to declare the variable and its type before assigning it a value. Python implies the variable type making it very quick and simple to declare a variable and assign it a value.

To declare a variable and its value, simply give the variable a name, use an "=" sign and then assign the variable its value. The Python interpreter will imply the type at the time of execution. You can also force the variable type. Often times you need to do this when using a number, but the method or function you are passing it to is expecting a string. Python PEP 8 also states that variables should be 3 or more characters, however best practice states that variable names should be as descriptive as possible. So `target_ip_address` is a lot better than `x` because it tells you what the variable is.

We will look at three main types of variables in this lesson. Integer `int()`, float `float()` and string `str()`. Integer is just that, any positive or negative whole number or integer. When declaring an integer simply assign the variable a whole number. `x = 7`

Float on the other hand, is a floating point decimal value. You can declare a float by adding a .0 to the end of a normal integer or adding `float()` around the value. `y = 40.0` or `y = float(40)` This distinction is critical when calculating math equations. If you divide two integers and there is a remainder, it will be lost. You need to use the float in order be able to have an accurate calculation.

A string is really just a string of characters or what we would think of as a word. When declaring a string, simply surround the value in single or double quotes. `z = "spam"` or `z = 'spam'` Python doesn't care which, but the same can't be said for other programming languages! 

In lower level programming languages like C, you can declare a variable as a character `char`, but in Python we never really need to use that. String is always used instead, or inferred when declaring the variable. You can iterate through a string like it is a list because in reality it is a list of characters. 

```python
x = 32
y = 40.0
z = "spam"

print type(x)
print type(y)
print type(z)

# returns <type 'int'>
# returns <type 'float'>
# returns <type 'str'>
```

You can find the type of a variable by using a debugger or inserting a quick check in your code:

```python
a = str(99)

print type(a)
# returns <type 'str'> 
```

See the difference when making calculations using integers:

```python
a = 17
b = 3

c = a / b

print c
# returns 5
```

Now do the same calculations using floats instead:

```python
a = 17.0
b = 3

c = a / float(b)

print c
# returns 5.6666666666667
```