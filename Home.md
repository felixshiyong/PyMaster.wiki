Welcome to the PyMaster wiki!
Share wisdoms for Py projects with Py engineers

# Chap1: Basics 
## Installation:
https://www.tutorialspoint.com/python/python_environment.htm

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
https://www.tutorialspoint.com/python/python_strings.htm

## Operations for List : 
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
Python Expression	Results	Description <br />
L[2]	'SPAM!'	Offsets start at zero<br />
L[-2]	'Spam'	Negative: count from the right<br />
L[1:]	['Spam', 'SPAM!']	Slicing fetches sections<br />


