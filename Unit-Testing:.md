A unit testing is a procedure used to verify that a particular module of ource code is working properly
companys wants to achieve three related goals :
•	Faster time-to-market

•	Higher quality

•	more flexibility


## xUnit.net:

xUnit.net is a unit testing tool for the .NET Framework. Written by the original inventor of NUnit, xUnit.net is the latest technology for unit testing C#, F#, VB.NET and other .NET languages. Works with ReSharper, CodeRush, and TestDriven.NET. 
xUnit.net is a developer testing framework, built to support Test Driven Development, with a design goal of extreme simplicity and alignment with framework features. It is compatible with .NET Framework 2.0 and later, and offers several runners: console, GUI, MSBuild, and Visual Studio integration via TestDriven.net, CodeRush Test Runner and Resharper. It also offers test project integration for ASP.NET MVC.
xUnit.net is even used internally by some high profile Microsoft projects such as: 
ASP.NET Web Stack 
Entity Framework

### Advantages:
•	It is integrated into different add-ons for Visual Studio like Resharper, it supports in TeamCity and it has stand-alone test launcher

•	xUnit.net is a standalone framework – it can be run anywhere without requiring installation, simply by copying the correct files.

•	There are a much wider variety of assertions provided by xUnit.net by default compared to MSTest.

•	Out of the box xUnit.net can accept input from the following sources:

•	Inline data 

•	Property data 

•	Excel spreadsheet 

•	OleDb connection 

•	SQL Server database

•	xUnit.net provides it’s own custom MSBuild task which allows direct integration into the build process.

### Disadvantages:

•	It doesn't support trace output (by design apparently). No Console

•	No Trace/Debug

•	Basically test your code but you can't work out why it failed.

•	Unlike MSTest which provides project items and snippets with the IDE, xUnit.net does not provide any by default


## NUnit:

### Advantages:
•	Fast and less costly

•	Test Isolation “Any Unit Test is better than none”

•	Environment Isolation – Use Mock Objects

•	Unit testing gives you a safety net when programmers refactor or add functionality

•	Unit tests can be used as documentation for other programmers

•	Development process becomes more flexible 

### Disadvantages:
•	Unnecessary Unit Tests can lead to considerably high maintenance cost to your overall project “Any Unit Test is better than none”


## Junit:

### Advantages:
•	Alternate front ends to display results of tests are available like command line, AWT and Swing.

•	Separate class loaders for each unit test to avoid side effects.

•	Provides methods like setUp and tearDown for standard resource initialization.

•	A set of assert methods to check results of tests.

•	Integration with popular tools such as Ant and Maven and IDE’s like Eclipse and Jbuilder. 

### Disadvantages:
•	Cannot do dependency testing. TestNG allows this.

•	Not suitable for higher level testing. (Large test suites.)


## TestNG:


### Advantages :

•	It generate logs

•	You can do parallel testing

•	Annotations helps to set program/function priority easy

•	Allow to generate HTML report of execution

•	You can group test cases

•	You can set test cases priorities.

•	You can do data Parameterization

•	TestNG really makes automation testing easy.

•	In TestNG Annotations are easy to understand over JUnit.

•	In TestNG there is no constraint like you have to declare @BeforeClass and @AfterClass, which is present in JUnit.

•	As method name constraint is present in JUnit, such method name constraint is not present in TestNG and you can specify any test method names.

•	In TestNG enable you to grouping of test cases easily which is not possible in JUnit.

•	TestNG supports following three 3 additional setUp/tearDown level:

•	@Before/AfterSuite, @Before/AfterTest and @Before/AfterGroup.

•	TestNG do not require extend any class.

•	TestNG allows us to define the dependent test cases each test case is independent to other test case.

•	TestNG allows us to execute of test cases based on group. Let’s take a scenario where we have created two set of groups “Regression” & “Sanity”. If we want to execute the test cases under Sanity group then it is possible in TestNG framework.

•	Parallel execution of Selenium test cases is possible in TestNG.

### Disadvantages:
•	Still it depends on you and your actual requirement.

•	No need to use TestNG if you do not want to prioritize your test and do you want to use annotation

## PHPUnit:

### Advantages:

•	code coverage should more accurately show code that was actually tested.

•	Testing gives code authors and reviewers confidence that patches produce the correct results. 

•	Detect errors just after code is written. 

•	The tests are run at the touch of a button and present their results in a clear format. 

•	Tests run fast.

•	The tests do not affect each other. If some changes are made in one test, the results of others tests do not change.

### Disadvantages:

•	The risks is that sometimes a test is meant to test multiple functions and it would require having multiple @covers annotations

•	If you change the method or function name and don't update the @covers annotation, then your code coverage won't cover the function or method you actually tested.

•	Some people have trouble with getting started: where to put the files, how big the scope of one unit test is and when to write a separate testing suite and so on. It would be difficult to write a test for people who are not programmers or familiar with PHP


## RSpec:

### Advantages:

•	If there is a failure, it prints how to run just that one test at the bottom of the output. 

•	One can easily copy and paste that line and run just the one test.

### Disadvantages:

•	RSpec is a DSL for writing tests.this is probably RSpec’s largest weakness.


## Jmockit:

### Advantages:

•	Setup for JMockit is easy

•	No specific annotation for partial mock

•	Mocking exception throwing with JMockito is especially easy.

•	Easily configured

•	Record-replay-verify pattern

•	Easiness
### Disadvantages:

•	Must use a Java agent to do bytecode instrumentation. 

•	Can't use the signed junit.jar file shipped with Eclipse. 

•	Have to learn a mock API.


## Html Unit:

### Advantages:

•	Able to run far more instances simultaneously than non-headless drivers.

•	Can make use of large amounts of factory-generated or manually created test variables in Data-Driven Testing

•	Run-time can be reduced by up to 50% for most tasks.

•	Can be executed without taking up the screen context of a computer.

### Disadvantages:

•	Hard to debug inconsistent failures on locating elements due to page loading too fast 

•	Unintended interactions (losing the benefit of automated UI testing vs integration or unit testing) due to speed/headless state of browser 

•	Code for non-headless drivers will not always work when driver is switched to htmlunit. I.e. switching between ChromeDriver and FirefoxDriver is usually pretty consistent in success rate with same code, but switching to HtmlUnit might need extra tending to.

