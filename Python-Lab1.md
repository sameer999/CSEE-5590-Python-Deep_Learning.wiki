**# Python-Lab1**

Team member 1: Siva Sameer Krishna. Yarlagadda

class Id: 44

Team Member 2: Sai Nagarjuna. Kolla

class Id: 18

**1. **

Transactions are classified as Deposit and Withdrawl.

Program should read transactions from console and calculate total amount.

Deposited amounts are added and withdrawl amounts are subtracted and final result is displayed.


## Program:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-1/Documentation/a1.JPG)

### Output:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-1/Documentation/a2.JPG)


**2.**

Given a list of nested tuples, dictionary data type has to created from the input with keys and values sorted.

sorted function, lambda are used.

### Program:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-1/Documentation/b1.JPG)

### Output:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-1/Documentation/b2.JPG)


**3.**

Student names for classes Python and Web application are taken from the console and maintained in the form of lists.

These lists are converted to sets to perform set operations.

Set operators: Intersection operator (&), Symmetric difference (^) are used.

### Program:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-1/Documentation/c1.JPG)

### Output:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-1/Documentation/c2.JPG)

**4.**

Given a string, we need to retrieve the longest substring with no repeating characters and also the length of the it.

Each character in the string is scanned and if it is present in the list, copy of it is stored.

Extract the substring from starting character upto the scanned character which is found and goes on.

Finally from all the substrings , we take the maximum length substring using max().

Algorithm takes** O(n)** time.

### Program:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-1/Documentation/d1.JPG)

### Output:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-1/Documentation/d2.JPG)


**5.**

Airline reservation system program is developed using OOPS concepts of Python.

5 classes Flight, passenger, Employee, Fare, Baggage, Ticket.

Each class members are initialized with a __init__ constructor.

**Private variables:**

1. In Employee class emp_id is declared as Private.
2. In Passenger class passport_number is declared as Private.

**Inheritance:**

Baggage is the parent class, Fare is subclass.

**Multiple Inheritance:**

Ticket is sub class, Passenger and Fare are parent classes.

Also **Multi level inheritance** is present here, because Fare class is derived from Baggage class.

### Program:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-1/Documentation/e1.JPG)

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-1/Documentation/e2.JPG)

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-1/Documentation/e3.JPG)

### Output:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-1/Documentation/e4.JPG)

**6.**

Extract the content from the web page which contains table and the content has to be stored in a file on local system.

Request and Beautiful Soup libraries are imported.

Based on the URL, web page is extracted using Request library functions.

Extracted Page is then parsed using Beautiful soup-html parser to get a defined structure .

Using specific tags we extract the required content(states and their capitals) from the table and store it in a file **href.txt** which is initially opened in write mode.

### Program:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-1/Documentation/f1.JPG)

### Output:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-1/Documentation/f2.JPG)


**References:**

1. https://stackoverflow.com/

2. https://www.geeksforgeeks.org/

















