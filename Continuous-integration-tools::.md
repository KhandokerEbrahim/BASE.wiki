## Buildbot:

### Advantages:

•	Highly configurable builds

•	Hosted internally

•	Free open source

•	No external web fonts by default

•	They build your code and run your tests without your conscious involvement

•	They can build your code and run your tests in multiple environments.

•	They provide a de facto set of docs on your build & test environment

•	They are evidence that it is possible to build your code and run your tests on at least some platform.

•	They can run all the tests, even the slow ones, regularly.

### Disadvantages:


•	It's online documentation is very sparse and it is very difficult to find docs for a consistent version number. Most of my gripes are with the Buildbot Website itself more than the product.

•	Flexibility comes with a cost and you have to be a programmer to do something beyond trivial. Some of Buildbot extensions were hard to customize and reuse

•	The learning curve to get started with this was much heavier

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

•	Errors messages are not very clear about what went wrong

•	User management is a bit simple, and it is hard to manage users across multiple clients with the Jenkins internal database.

•	Automated deployment and configuration of Jenkins itself. The config files are hard to template out and change with each version.

•	Windows Slaves. Windows Java slaves are unreliable, especially when run as a service.

•	With growing audience of Jenkins within our company the performance and thus usability of the Jenkins control page becoming more and more critical issue. All projects are listed in a single page without paging and it's an issue when you have many hundreds of projects listed...

•	Learning curve is a little too steep: newcomers spend weeks to familiarize themselves with Jenkins. Configuring a project in Jenkins is not as intuitive as we would like it to be.



## Perforce Helix:

### Advantages:

•	Workspace model: check out and work in a subset of the codebase, either as a Git repository or as a workspace in P4V, an IDE, or other clients. This lets you make changes that are atomic across the entire codebase instead of just within a repository.  (and you get the convenience of only having to sync the parts of the project that you actually need on that system.)

•	Fine-grained access control. Set permissions down to the file level, not just repository or branch level.

•	Support for very large codebases. You don't need to do the repository planning phase of setting up a large project, as you would with other Git management packages, since developers can configure workspaces to contain just the parts they need.

•	Drag-and-drop versioning for office users through Perforce Commons. Easy to share versioned files with non-developer users, who can work in a simple web interface with history and comments

•	The Perforce visual client makes it easy to track changelists and file history

•	Very stable with high performance

•	Diff tool makes identifying code changes a snap

•	Works nicely with Visual Studio via plugin

•	Perforce Visual tool (P4V) is very extensive and pretty well organized. Perforce has a built in history tool.

•	Very good history view: you can see when your code was last changed, committed, and by whom.

•	You can add a lot of columns and history view, and sort a file by any of the columns.

### Disadvantages:

•	Performing integrations is somewhat confusing for new users

•	Managing multiple workspaces can get difficult

•	Backing out changes can be problematic if split across multiple change lists

•	The UI can be hard to navigate for people new to the product.

•	It could do with some simplification in areas such as connecting to servers, etc.

•	UI seems dated.

•	I was having a hard time learning it. Even if you are an experienced developer, there is some learning curve.

•	Can be slow when working with large data sets at once.

•	When working on multiple workspaces on the same machine, Perforce can make it difficult not to mess up the code.


## Bamboo:

### Advantages:

•	Has a better UX, has support, and goes through QA.

•	The best JIRA integration

•	First-class support for deployments

•	Painless CL on the branch

•	Automated merging

•	Whiz-bang extras for testing

•	Flexible CL & CD pipelines

•	On-the-fly customizations

•	Powerful build agent management

•	Legendary support & resources

•	Fast import from Jenkins

•	Simple and intuitive drag & drop UI for designing Pipelines, based on the same tasks, jobs, stages principles of Continuous Delivery, Fanning out/in is trivial

•	Temporarily disabling/re-ordering stages, jobs or tasks is trivial. Jobs can be dragged/dropped between stages, stages and tasks can be dragged/dropped to re-order, with pop-up warnings if what you’re about to do doesn’t make sense.

•	Chaining pipelines together, while not as slick as GoCD, is also possible

•	A separate Deployment manager, in which you can easily manage deployment environments, track what you have released and where, and full traceability from a Release back to the Git commits and the JIRA issues it comprises.

•	Automatically detects new branches and builds them. It is even possible for the same pipeline to behave differently on branch build.

•	Build Artifacts are automatically managed through each pipeline run, right through to deployment; no need to stage artifacts in an external repository

•	Integration with other Atlassian product is, as you would expect, vastly superior to other combinations you can dream up.

•	Build Automation

•	Continuous Integration

•	Configuration Management

•	Continuous Deployment


### Disadvantages:

•	No passing of properties

•	No concept of build promotion

•	They could improve their pricing model for smaller teams

•	They can focus on mobile applications

•	The build plans seem to fail quite frequently. This occurs for no apparent reason. If it fails once, we will attempt to deploy again. Usually, after 2-3 times it will work.

•	The soon-to-be lack of a cloud solution has lost us as a customer


## Teamcity:

### Advantages:

•	TeamCity provides a great integration with git, especially Bitbucket.

•	When a new code release (build) fails TeamCity has a great tool for investigation and troubleshooting.

•	TeamCity provides a user-friendly interface. While some technical knowledge is required to use TeamCity, the design helps simply things.

•	Easy to set up. The UI is pretty easy to navigate and use. You can have your project up and running in minutes.

•	Good integration with various build frameworks/methodologies. You can run standard Maven, Ant or Gradle builds with virtually no customization.

•	Decent support for extensions via the plug-in mechanism. You can integrate with other popular tools such as Artifactory via plug-ins. Or write your own.

•	Ease of configuration. Some build systems are difficult to get started on. TeamCity can be up and running quickly.

•	Cross platform. TeamCity runs on most configurations, and a master can configure agents of other OS types, so it can build nearly anything.

•	Price. It's free for limited use, so you don't need to pay until you ramp up and are using it a lot.

### Disadvantages:

•	The upgrade process could be smoother. Moving from one major version to another involves jumping onto all your servers and often causes some pain.

•	Log formatting could be a little clearer, though that is true for almost all build systems.

•	Upgrade process can be a bit of a pain - have to do this manually on your server.

•	It's easy for the new user to get lost in the UI. Although this is true for most systems that offer such a wide range of configuration options.

•	Upgrading TeamCity is a long and manual process.

•	Java skills are needed to fully utilize TeamCity, although they are not necessary for basic or medium-level use.



## Circle ci:

### Advantages:

•	Automated builds! This is really why you get CircleCI, to automate the build process. This makes building your application far more reliable and repeatable. It can also run tests and verify your application is working as expected.

•	Simple. Unlike Jenkins, Teamcity, or other platforms, CircleCI doesn't need a lot of setup. It's completely hosted, so there's no infrastructure to set up. The config file does take a bit to understand, but if you follow their example and start with something small and add to it, you can get it up and going quicker than it first looks.

•	Scales easily. Again, since it's all cloud-based, you don't have to manage or scale infrastructure. Simply subscribe to the number of containers you want, and scaling up just means buying more containers.

•	CircleCI let us use someone else's infrastructure.

•	The circle.yml file for configuring a build was liked a lot more by our users because it was easy to use.

•	CircleCI is one of the few companies that can do iOS builds.

•	Clean user experience

•	Docker support

•	Fast and easy

•	Clean documentation

### Disadvantages:

•	Incomplete Docker support - currently CircleCi doesn't support docker exec (although they have a workaround), which is a little frustrating for our team.

•	Old Ubuntu versions - the containers used to use Ubuntu Precise which made provisioning more difficult, but they are currently moving to Trusty Tahr.

•	Proactive communication about updates and breaking changes

•	Questions to account rep can sometimes take too long (for us -- > 1 day) to respond


## Codeship:

### Advantages:

•	Pretty easy to set up.

•	Great documentation.

•	Can be integrated with top tech companies.

### Disadvantages:

•	User Interface.


## Travis:

### Advantages:

•	Lightweight and easy to set up

•	Free for open source projects

•	No dedicated server needed

•	Build matrix feature

### Disadvantages:

•	Enterprise plans come with a cost

•	Limited options for customization



