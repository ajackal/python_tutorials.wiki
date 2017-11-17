# For loops:
For loops are a very useful piece of logic to accomplish repetitive tasks. We can iterate through a range to simplify tasks. In this example we will print `spam!` 0 through 10 times while iterating through a list:

```python
for i in range(0, 10):
	print "spam!" * i
```

Here is a screenshot of the output of this code: ![Lesson 4: Spam!](https://github.com/ajackal/python_tutorials/blob/master/Lesson%204/for_loops.PNG)


You will also use a for loop to iterate through a list of objects. Given a list of numbers, we will iterate through the list, adding 5 to each item:

```python
items = [1, 3, 5, 2, 7, 9]

for item in items:
	print item + 5
```

The syntax is for a for loop is pretty flexible. You can replace `item` with whatever variable you want, Python knows what you mean. The same code could be re-written:

```python
items = [1, 3, 5, 2, 7, 9]

for i in items:
	print item + 5
```

## BUT!
It's always better to be more verbose when you are writing your code. This helps you understand it when you come back to it later; but even more important, it helps other people understand your code better! `items > i` in this case.


Here is a screenshot of the output of this code: ![Lesson 4: Looping through a list](https://github.com/ajackal/python_tutorials/blob/master/Lesson%204/for_loops2.PNG)

# One last thing!!

You can also iterate with a for loop through a string!

```python
word = "spam"
for letter in word:
    print letter
```
Give it a try!

Code References: [Lesson 4: Spam!](https://github.com/ajackal/python_tutorials/blob/master/Lesson%204/for_loops.py)

[Lesson 4: Looping through a list](https://github.com/ajackal/python_tutorials/blob/master/Lesson%204/for_loops_list.py)

