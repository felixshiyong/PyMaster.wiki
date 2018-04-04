Welcome to the PyMaster wiki!
Share wisdoms for Py projects with Py engineers

# Chap1: Basics 
## Installation:
[Installation Steps](https://www.tutorialspoint.com/python/python_environment.htm)

## Variables:
No declaration is required to reserve a space for variables. <br />
Standard data types:<br />
Numbers<br />
String<br />
List<br />
Tuple<br />
Dictionary<br />

The main differences between lists and tuples are: Lists are enclosed in brackets ( [ ] ) and their elements and size can be changed, while tuples are enclosed in parentheses ( ( ) ) and cannot be updated. Tuples can be thought of as read-only lists.<br />
Python's dictionaries are kind of hash table type. They work like associative arrays or hashes found in Perl and consist of key-value pairs. A dictionary key can be almost any Python type, but are usually numbers or strings. Values, on the other hand, can be any arbitrary Python object.<br />
Dictionaries are enclosed by curly braces ({ }) and values can be assigned and accessed using square braces ([]).

## Escape Characters: 
[Escape Characters Tips](https://www.tutorialspoint.com/python/python_strings.htm)

##
![](https://stackoverflow.com/questions/37845445/and-symbols-in-python)

## Operations for List : 
[] <br/>
del list1[2];
len([1, 2, 3])	3	Length <br />
[1, 2, 3] + [4, 5, 6]	[1, 2, 3, 4, 5, 6]	Concatenation <br />
['Hi!'] * 4	['Hi!', 'Hi!', 'Hi!', 'Hi!']	Repetition <br />
3 in [1, 2, 3]	True	Membership <br />
for x in [1, 2, 3]: print x,	1 2 3	Iteration <br />

Sr.No.	Function with Description<br />
1	cmp(list1, list2)
Compares elements of both lists. <br />
2	len(list)
Gives the total length of the list.<br />
3	max(list)
Returns item from the list with max value.<br />
4	min(list)
Returns item from the list with min value.<br />
5	list(seq)
Converts a tuple into list.<br />
Python includes following list methods<br />
Sr.No.	Methods with Description<br />
1	list.append(obj)
Appends object obj to list<br />
2	list.count(obj)
Returns count of how many times obj occurs in list<br />
3	list.extend(seq)
Appends the contents of seq to list<br />
4	list.index(obj)
Returns the lowest index in list that obj appears<br />
5	list.insert(index, obj)
Inserts object obj into list at offset index<br />
6	list.pop(obj=list[-1])
Removes and returns last object or obj from list<br />
7	list.remove(obj)
Removes object obj from list<br />
8	list.reverse()
Reverses objects of list in place<br />
9	list.sort([func])
Sorts objects of list, use compare func if given<br />

## Operations for Turpe
() <br/>
Python Expression	Results	Description <br />
L[2]	'SPAM!'	Offsets start at zero<br />
L[-2]	'Spam'	Negative: count from the right<br />
L[1:]	['Spam', 'SPAM!']	Slicing fetches sections<br />

## Operations for Dict
{} <br/>
dict = {'Name': 'Zara', 'Age': 7, 'Class': 'First'} <br/>
Sr.No.	Function with Description<br />
1	cmp(dict1, dict2)
Compares elements of both dict.<br />
2	len(dict)
Gives the total length of the dictionary. This would be equal to the number of items in the dictionary.<br />
3	str(dict)
Produces a printable string representation of a dictionary<br />
4	type(variable)
Returns the type of the passed variable. If passed variable is dictionary, then it would return a dictionary type.<br />

Python includes following dictionary methods −<br />

Sr.No.	Methods with Description<br />
1	dict.clear()
Removes all elements of dictionary dict<br />
2	dict.copy()
Returns a shallow copy of dictionary dict<br />
3	dict.fromkeys()
Create a new dictionary with keys from seq and values set to value.<br />
4	dict.get(key, default=None)
For key key, returns value or default if key not in dictionary<br />
5	dict.has_key(key)
Returns true if key in dictionary dict, false otherwise<br />
6	dict.items()
Returns a list of dict's (key, value) tuple pairs<br />
7	dict.keys()
Returns list of dictionary dict's keys<br />
8	dict.setdefault(key, default=None)
Similar to get(), but will set dict[key]=default if key is not already in dict<br />
9	dict.update(dict2)
Adds dictionary dict2's key-values pairs to dict<br />
10	dict.values()
Returns list of dictionary dict's values<br />

## Date and Time
import calendar<br />
cal = calendar.month(2008, 1)<br />
print ("Here is the calendar:")<br />
print (cal)<br />

## Exception and assertion
The assert Statement
When it encounters an assert statement, Python evaluates the accompanying expression, which is hopefully true. If the expression is false, Python raises an AssertionError exception.
The syntax for assert is −
assert Expression[, Arguments]
If the assertion fails, Python uses ArgumentExpression as the argument for the AssertionError. AssertionError exceptions can be caught and handled like any other exception using the try-except statement, but if not handled, they will terminate the program and produce a traceback.<br/>
An exception is an event, which occurs during the execution of a program that disrupts the normal flow of the program's instructions. In general, when a Python script encounters a situation that it cannot cope with, it raises an exception. An exception is a Python object that represents an error.

When a Python script raises an exception, it must either handle the exception immediately otherwise it terminates and quits.
Handling an exception
If you have some suspicious code that may raise an exception, you can defend your program by placing the suspicious code in a try: block. After the try: block, include an except: statement, followed by a block of code which handles the problem as elegantly as possible.<br/> 