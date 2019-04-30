## CODING STANDARD:
Coding standards are a set of guidelines, best practices, programming styles and conventions that developers adhere to when writing source code for a project. All big software companies have them.
Coding standards are collections of coding rules, guidelines, and best practices. Using the right coding standard helps you write cleaner code.

# What Are Coding Rules and Guidelines?
Coding rules and guidelines ensure that software is:
•	Safe: It can be used without causing harm.
•	Secure: It can’t be hacked.
•	Reliable: It functions as it should, every time.
•	Testable: It can be tested at the code level.
•	Maintainable: It can be maintained, even as your codebase grows.
•	Portable: It works the same in every environment.

We will use Java as our coding language.
There are some coding standard for Java:
##  Coding Standards for Components:
It is recommended to write components name by its purpose. This approach improves the readability and maintainability of code.
## Coding Standards for Classes: 
Usually class name should be noun starting with uppercase letter. If it contains multiple word than every inner word should start with uppercase.
Eg: String, StringBuffer, Dog
## Coding Standards for Interface: 
Usually interface name should be adjective starting with uppercase letter. If it contains multiple word than every inner word should start with uppercase.
Eg: Runnable, Serializable, Comparable
## Coding Standards for Methods: 
Usually method name should either be verb or verb noun combination starting with lower letter. If it contains multiple word than every inner word should start with uppercase.
Eg: print(), sleep(), setSalary()
## Coding Standards for Variables:
Usually variable name should be noun starting with Uppercase letter. If it contains multiple word than every inner word should start with uppercase.We will use Pascle Case. 
Eg: Name, Age. MobileNumber
## Coding Standards for Constants: 
Usually constant name should be noun. It should contain only uppercase If it contains multiple word than words are separated with ( _ ) underscore symbol. Usually we declare constants with public static and final modifiers.
## Java Bean Coding Standards: 
A Java Bean is a simple java class with private properties and public getter and setter methods
## Getter Methods:
1.	It should be public method
2.	Method name should be prefixed with “get”
3.	It should not take any argument
## Setter Methods:
1.	It should be public method
2.	Return Type should be void
3.	Method name should be prefixed with “set”
4.	It should take some argument

`public class StudentBean{`
`private String name;`
`public void setName(String name){`
`this.name=name;`
`}`
`public String getName(){`
`return name;`
`}`
`}`


Note: For boolean properties getter method can be prefixed with “get” or “is”
## Coding convention for Listners:
•	To register a Listner method name should prefixed with add
Eg: public void addMyAccountListner( MyActionListner);
•	To unregister a Listner method name should prefixed with remove
Eg: public void removeMyAccountListner( MyActionListner);
# CASE
There are two types of case in writing code:
## 1.CAMEL CASE:
Camel case (stylized as camelCase; also known as camel caps or more formally as medial capitals) is the practice of writing phrases such that each word or abbreviation in the middle of the phrase begins with a capital letter, with no intervening spaces or punctuation. Common examples include "iPhone" and "eBay".
## 2.PASCAL CASE:
Pascal case usually used for writing class names. If you name your class with one or more than one word then each word should begin with capital letter.
For example a class for finding students when you know their name can be named in pascal casing as FindStudentByName. Here you can see every word start with a capital letter. 

We will use Pascal Case in our coding.
