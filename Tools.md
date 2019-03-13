# 1 CSS
## CSS Advantage

CSS handles the look and feel part of a web page. Using CSS, you can control the color of the text, the style of fonts, the spacing between paragraphs, how columns are sized and laid out, etc.
The following are the advantages of CSS −

•	CSS saves time - You can write CSS once and then reuse the same sheet in multiple HTML pages. You can define a style for each HTML element and apply it to as many Web pages as you want.

•	Easy maintenance − To make a global change, simply change the style, and all elements in all the web pages will be updated automatically.

•	Global web standards − Now HTML attributes are being deprecated and it is being recommended to use CSS. So it's a good idea to start using CSS in all the HTML pages to make them compatible with future browsers.

•	Platform Independence − The Script offer consistent platform independence and can support latest browsers as well.


## CSS Disadvantages
 
•	Come in different levels - There’s CSS, CSS 1 up to CSS3, which has resulted in confusion among developers and web browsers. One type of CSS should be enough. It would be preferable than having to choose which CSS level to use.


•	Fragmentation - With CSS, what works with one browser may not always work with another. This is why web developers have to test for compatibility, running the program across multiple browsers before a website is set live. If only people use Mozilla or Chrome, but they don’t.



•	Lack of security - Because it is an open text-based system, CSS doesn’t have the built-in security that will protect it from being overridden. Anyone who has a read/write access to a website can change the CSS file, alter the links or disrupt the formatting, whether by accident or design.
# 2 PHP
# 3 MySQL
# 4 Java
# 5 Unit Testing Tools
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


# 6 Continuous Intregrating Tool


## Buildbot:

### Advantages:

•	Highly configurable builds

•	Hosted internally

•	Free open source

•	No external web fonts by default

•	They build your code and run your tests without your conscious involvement

•	They can build your code and run your tests in multiple environments.

•	They provide a de facto set of docs on your build & test environment.

•	They are evidence that it is possible to build your code and run your tests on at least some platform.

•	They can run all the tests, even the slow ones, regularly.

### Disadvantages:

•	It's online documentation is very sparse and it is very difficult to find docs for a consistent version number. Most of my gripes are with the Buildbot Website itself more than the product.

•	Flexibility comes with a cost and you have to be a programmer to do something beyond trivial. Some of Buildbot extensions were hard to customize and reuse

•	The learning curve to get started with this was much heavier.

•	Debugging not easy



## Jenkins:

### Advantages:

•	Easy installation

•	There are a lot of plugins that can be installed on Jenkins to integrate different build and analysis tools

•	Open source with great support

•	Build and deployment automation. You can build almost any code base from most standard code repositories and push the artifacts to the application servers.

•	Many plugins. The Plugin community is huge, so if Jenkins doesn't do something out of the box, there is probably a plugin to do it.

•	Multiple step orchestration. Any build can be created with many steps, including pre and post build. Additionally, you can tie builds together.

•	Delivery: Jenkins does a perfect job in hands of our Release Engineering department to provide new product builds to numerous projects in timely fashion.

•	Continuous Integration: Quality Assurance team does not start working on a System Test of the new build until it passed an automated Sanity Test in a CI environment.

•	Delivery (again): Development and QA teams no more spending hours looking at terminal screens while installing a new build to target environment and moreover we're now guarded from human errors in this automated process, thus saving precious time.

### Disadvantages:

•	UI Interface it’s very intuitive

•	Configuration is a bit confusing

•	Errors messages are not very clear about what went wrong.

•	User management is a bit simple, and it is hard to manage users across multiple clients with the Jenkins internal database.

•	Automated deployment and configuration of Jenkins itself. The config files are hard to template out and change with each version.

•	Windows Slaves. Windows Java slaves are unreliable, especially when run as a service.

•	With growing audience of Jenkins within our company the performance and thus usability of the Jenkins control page becoming more and more critical issue. All projects are listed in a single page without paging and it's an issue when you have many hundreds of projects listed.

•	Learning curve is a little too steep: newcomers spend weeks to familiarize themselves with Jenkins. Configuring a project in Jenkins is not as intuitive as we would like it to be.



## Perforce Helix:

### Advantages:

•	Workspace model: check out and work in a subset of the codebase, either as a Git repository or as a workspace in P4V, an IDE, or other clients. This lets you make changes that are atomic across the entire codebase instead of just within a repository.  (and you get the convenience of only having to sync the parts of the project that you actually need on that system.)

•	Fine-grained access control. Set permissions down to the file level, not just repository or branch level.

•	Support for very large codebases. You don't need to do the repository planning phase of setting up a large project, as you would with other Git management packages, since developers can configure workspaces to contain just the parts they need.

•	Drag-and-drop versioning for office users through Perforce Commons. Easy to share versioned files with non-developer users, who can work in a simple web interface with history and comments.

•	The Perforce visual client makes it easy to track changelists and file history

•	Very stable with high performance

•	Diff tool makes identifying code changes a snap.

•	Works nicely with Visual Studio via plugin.

•	Perforce Visual tool (P4V) is very extensive and pretty well organized. Perforce has a built in history tool.

•	Very good history view: you can see when your code was last changed, committed, and by whom.

•	You can add a lot of columns and history view, and sort a file by any of the columns.

### Disadvantages:

•	Performing integrations is somewhat confusing for new users.

•	Managing multiple workspaces can get difficult

•	Backing out changes can be problematic if split across multiple change lists

•	The UI can be hard to navigate for people new to the product.

•	It could do with some simplification in areas such as connecting to servers, etc.

•	UI seems dated.

•	I was having a hard time learning it. Even if you are an experienced developer, there is some learning curve.

•	Can be slow when working with large data sets at once.

•	When working on multiple workspaces on the same machine, Perforce can make it difficult not to mess up the code.


