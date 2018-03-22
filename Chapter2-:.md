# Chap2 Advanced 
## Class
class Employee: <br/>
>   'Common base class for all employees' <br/>
>   empCount = 0 <br/>
>   def __init__(self, name, salary):<br/>
>>      self.name = name<br/>
>>      self.salary = salary<br/>
>>      Employee.empCount += 1<br/>
>   def displayCount(self):<br/>
>>     print "Total Employee %d" % Employee.empCount<br/>
>   def displayEmployee(self):<br/>
>>      print "Name : ", self.name,  ", Salary: ", self.salary<br/>

`class Employee:`
`   'Common base class for all employees'`
`   empCount = 0`
`   def __init__(self, name, salary):`
`      self.name = name`
`      self.salary = salary`
`      Employee.empCount += 1 `
`   def displayCount(self):`
`     print ("Total Employee %d" % Employee.empCount)`
`   def displayEmployee(self):`
`      print ("Name : ", self.name,  ", Salary: ", self.salary)`
`print ("Employee.__doc__:", Employee.__doc__)`
`print ("Employee.__name__:", Employee.__name__)`
`print ("Employee.__module__:", Employee.__module__)`
`print ("Employee.__bases__:", Employee.__bases__)`
`print ("Employee.__dict__:", Employee.__dict__)`

## Regular Expression
re - re.match(pattern, string, flags=0) <br/>
re - re.search(pattern, string, flags=0) <br/>
[Regular Expression Web](https://www.tutorialspoint.com/python/python_reg_expressions.htm) <br/>

Matching Versus Searching<br/>
Python offers two different primitive operations based on regular expressions: match checks for a match only at the beginning of the string, while search checks for a match anywhere in the string (this is what Perl does by default).<br/>

## Common Gateway Interface & Web Programming.
[CGI web](https://www.tutorialspoint.com/python/python_cgi_programming.htm) <br/>
[WebProgramming Page](https://wiki.python.org/moin/WebProgramming)<br/>

### _Server Programming_

### _Client Programming_

### _Related Links_

## Database access
[Database access Web](https://www.tutorialspoint.com/python/python_database_access.htm)<br/>



