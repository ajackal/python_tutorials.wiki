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

Here is a screenshot of the output of this code: ![Lesson 4: Looping through a list](https://github.com/ajackal/python_tutorials/blob/master/Lesson%204/for_loops2.PNG)


Code References: [Lesson 4: Spam!](https://github.com/ajackal/python_tutorials/blob/master/Lesson%204/for_loops.py)

[Lesson 4: Looping through a list](https://github.com/ajackal/python_tutorials/blob/master/Lesson%204/for_loops_list.py)

