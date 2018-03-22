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




