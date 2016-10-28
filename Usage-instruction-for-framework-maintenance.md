# Usage instruction for framework maintenance

## Naming conventions
###Driver

A driver is a component that interacts with an interface for us. Most drivers are third party drivers, like Selenium WebDriver, Jasmine, SoapUI, Sikuli or similar.

###Runner

A runner is the component used to run the test and to collect and gather test result status as well as providing assert library at runtime. This test automation solution utilizes JUnit as a test runner. The reason for choosing JUnit is the possibility for parallel test execution and the Assume command providing the possibility to mark some test case results as suspect at runtime.

###Framework

A framework provides structure and enhanced logging to the test automation solution. It's basically the stuff between the driver and the test in the top most figure of this document.

###Data factory

A data factory is a helper class that manages test data and makes sure a test case has valid test data to work with. The data factory might for example use mechanisms like:

* Data generation in system under test using for example SQL
* Backup/restore possibilities of atomic entities or whole databases
* Searching for relevant data to use in the system under test
* Using API:s to construct data in the system under test simulating an external system providing data
* Running scripts and batches to make sure data is in a relevant state

Sometimes the need for time travelling possibilities has to be implemented in the system under test to fast-forward long term time dependant processes.

##Coding guidelines

### Self-contained solution

Make sure all dependencies are taken care of through the maven pom file.
Also pay attention to the code structure and make sure it can run as a runnable jar file from the command line.

### Comments

Write javadocs style comments for all public methods of any class.

### Scan for security weaknesses

Scan all code for weak access restrictions to classes and methods.

### Document code structure in readable format

Describe conceptual design of features in this document to make it easy for new people to understand code structure.

### Write unit tests for framework methods

Methods and classes in framework and support classes should be covered with unit tests. 
Unit tests should include null input tests.
Unit tests should be placed in the same package as the classes they test to keep separation of concerns while enabling package-private access to ensure testability. 
Unit test classes are named as the class they test, but with the suffix '_Tests'. Normally unit test classes do not extend the TestSet class.

### Run the unit tests before check-in

The unit tests should be run green before each check-in. Anyone who breaks the build when it could have been prevented by running proper tests will have to provide compensation in beer, stuffed animals, cookies or cake.

### Logging element names

When designing a glue class for a new driver it's beneficial to use log identification strings for elements without any quotation marks around the object name since the log file is split for quotation marks to understand what is data element in data elements. Generally this is not beneficial for log row similarity checking for error grouping.

### Naming syntax
* **Classes** are substantives written with initial capital letter, and capital letters for all words in classes _MyClass_.
* **Methods** are verbs written with initial small letter, but with capital initial letters for all consecutive words, e.g. _myMethod_.
* **Variables** are written with initial small letter, but with capital initial letters for all consecutive words, just like methods. E.g _myVariable_.
* **Constants** are written with purely capital letters and underscore sign between words, e.g. _MY_GLOBAL_CONSTANT_.
* **Enum** names are classes in Java. Hence they are written with initial capital letter. _MyEnumName_.
* **Enum values** are constants, and are written like constants, e.g. _MY_ENUM_VALUE_. Note: There is a method for converting a enum value to friendly string with initial capital letter and space character instead of underscore.
***
# Creating a plug-in
This framework support three kinds of plugins. Either new driver plugins, or new reporting plugins for test runs, or new reporting plugins for test cases.

---------------------------- Infoga bild-------------------------------------------------------

## GUI Driver plugins

Support for new third party drivers can be achieved by creating a "glue class" that makes the driver methods implement the **GuiDriver** interface. It is strongly encouraged to also implement an abstraction of GUI elements used, by letting them imlement the **GuiElement** interface. In the long run this makes it easy to substitute driver when new ones emerge.

Generally speaking the **GuiDriver** interface implementation methods could be grouped in a few categories.
For explanations of the log levels mentioned below, please see the Log levels section.

## Navigational methods

Methods like for example click(), or write(). These are used to drive the test flow forward. Generally speaking the navigational methods return void, and only log the following log levels to the test case log.

* Executed
* Execution problem
* Framework error

Navigational methods might stop further test case execution if the problems are severe.

## Flow control methdos

Methods like for example _isDisplayed()_, _isNotDisplayed()_ act to support execution and flow in a test case. These methods return true or false and only log debug log levels.

## Verification methods

Verification methods are used to assess states of something, like verifyObjectIsDisplayed(). They generally doesn't have return values, but log results to the test case log in the following log levels.

* Debug
* Verification passed
* Verification failed
* Verification problem
* Framework error

## Reporting plugin

This framework has its own reporting mechanism out of the box, but you might want to propagate test results to a test management system in order for the test results to be easily followed up upon, or for ease of communication purposes.

Currently reporting plugins are only implemented at the test case level and the test run level.

## Implementing a new test case reporter plugin

To introduce new reporting mechanism for test cases, or to discontinue some of the old ones, create a class implementing the **TestCaseLogReporter** interface, and make sure the **TestCase** class '**reporters**' field adds an instance of that class.

## Implementing a new test run reporter plugin

To introduce new reporting mechanisms for test runs, or to discontinue some of the old ones, create a class implementing the **TestRunReporter** interface, and make sure the **TestRun** class '**reporters**' field adds an instance of that class.

***

## Packages in framework

The framework code has been divided into packages for ease of understanding.
_Packages_:
* `se.claremont.autotest.common`	Core functionality of the framework. Logging, test entities, management of known errors.
* `se.claremont.autotest.support`	Optional methods for data management, static methods and debugging.
* `Driver glue code`	A package for each driver. For example 'se.claremont.autotest.webdrivergluecode'.
* `Technology/interface support packages`	A package to enable access to each technology or interface type. For example 'se.claremont.autotest.websupport'

##Current dependencies

Several dependencies are used in the solution. These are referenced via the maven pom-file.

 **Current dependencies include**:

* `JUnit`	Test runner.
* `Selenium WebDriver`	Driver for web based systems. Chosen for multi-browser support.
* `OkHttp3`	HTTP driver, for REST interface support.
