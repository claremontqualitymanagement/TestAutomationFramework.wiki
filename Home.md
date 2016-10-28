# Welcome to the TestAutomationFramework wiki!

## Getting started
To get going we suggest starting with the [Getting started](https://github.com/claremontqualitymanagement/TestAutomationFramework/wiki/Getting-started).

## TAF Introduction
For a more comprehensive documentation on the TAF architecture, look into the [TAF Introduction](https://github.com/claremontqualitymanagement/TestAutomationFramework/blob/master/documentation/TAF%20introduction.html). This file, however, is best viewed copied locally and opened in a browser. The TAF introduction originally was an architecture document, and as such also include information on 
* The basics concepts behind TAF
* How-to's
* Code components
* Reporting plug-in structure
* Technology driver plug-in structure
* Information structure
* Naming conventions
* Coding guidelines
* Command line interface usage

...and more. 

## Contributors are also welcome to our Trello board
We currently use [Trello](https://trello.com/b/TSvWLolX/release-1) for task management. We'll grant permission for any contributor.

# Basic concepts

The solution is intended to reside on fundamentally sound architecture principles, with thought given to independence and integration of concerns internally in code and components.

The test automation framework was developed with ease of use and minimum maintenance in mind. It is developed around a few central concepts and ideas that has been turned into features.

## Extendability

This solution is implemented with object factory patterns and a plug-in structure for implementing different driver support to ease extendability and adaptation.

## Separation of concerns

The framework is component based and should be a different entity than the test and the application description all-together.
This makes version management of the framework as one component and the application description and tests as one component possible.

## Page classes with object definitions

Element descriptions defined as static objects in classes - and not their actual run time version. This makes it possible to only update in one place when the GUI changes.

## Abstraction between driver, runner and framework

This makes it possible to update driver or runner when new tools come in fashion or the technology in the system under test is updated so the driver has do be updated.

## Ease of debugging

Logging levels for different types of testCaseLog entries, both navigational, verificational or framework derived ones as well as screenshots and extra info to the testCaseLog when errors occur.
Test case data is stated and managed in a controlled fashion.

## Ease of understanding test result

Summary report is presented in different channels, with statistics, links to detailed test results, grouping of similar errors, presentation of known errors and more.

## No nagging

Support for grouping of errors if several test cases encounter similar errors and support for managing known errors that are treated different from new errors.
Known errors can be entered both for individual test cases and for whole test sets at a time.

Basically only the information you kneed, when you need it.

## Ease of test case implementation for non-technical staff

The use of Test Actions and pre-defined GUI-objects makes script creation intuitive through IDE auto-completion.

## Portable tool solution

Included tools are all open-source and Java compatible for platform support, scalability and portability.
Tools and architecture are also chosen to be able to interact with multiple types of interfaces and technologies - for example different web browsers.

## Support for CI/CD

Using standard Java and standard Java components integration with CI servers are ensured.

# Intended structural layout
Given that this documentation is included in the code itself, the code itself might be alterable. However, the intended structural layout is described below.

---------------------------- Infoga bild-------------------------------------------------------

The user describes the tests in test specifications. The test specifications consist of test action calls. The test actions make use of GUI elements described in page objects and navigational components that also make use of GUI elements of page objects, but possibly also from test data factories.

The use of these application description components are not mandatory, but encouraged.

The framework makes sure the test runs and the results are reported correctly. The framework make sure the interaction with the GUI elements are carried out by the driver abstraction layer. The driver abstraction layer is simply a layer that makes shifting driver easier when new technologies or test tools come in fashion.

The framework is a component that can be version managed apart from application related code for the system under test.

Application related code are the test part above and the _application description_ part.

# Information structure

The information entities in the system include:

* Test run
* Test set
* Test case

---------------------------- Infoga bild-------------------------------------------------------



Each test execution is a new test run.
A test run can run tests from many test sets.
Each test set consists of one or more test cases.

Known errors can be stated for both test cases and test sets. Displaying known errors are suppressed unless they are encountered. If encountered they are displayed both in the summary report and the test case logs for the test cases where they were identified.

## Test case logging

Information about events during execution of a test case is gathered in a test case testCaseLog of the Log class, consisting of testCaseLog posts. After execution of a test case the testCaseLog is saved as HTML document and/or a test document for the test case. Screenshots that has been taken during execution is referenced into the testCaseLog files.
If no errors are encountered during execution of a test case the debug testCaseLog posts are cleaned out prior to saving the testCaseLog.

## Test run summary report

After each test case execution the test testCaseLog is being analyzed for the summary report that is produced after each test run if the test case count for test cases executed is more than one. This number is chosen due to debugging or creation of test cases often makes you run single test cases, and the fact that a summary makes minimum sense if only one test case has been executed.

At the end of a test run the test summary report is being compiled and saved, if more than one test case has been executed.

## Test case data

Each test case has a list of test data used during test execution. This mechanism is implemented for ease of debugging, and is displayed in the test case testCaseLog generated after test case execution.

If no test case data is saved during execution the test case data section of the test case testCaseLog is suppressed.

## Settings

Default settings are saved in a runSettings.properties file at first run. These settings may be altered from the file itself, or overridden when the test automation solution is used from the command line.

***
###Note:

Settings can be normal, or set as hidden properties. The hidden properties work in the same way, but are not displayed in reports. Hidden properties can for example be passwords.
***

# Usage instruction for test implementers

This chapter contain usage instructions for people mainly interested in using this framework. It aims at describing ways of working and best practices.

## Interpreting logs

The better one get at analyzing the logs, the easier it get to perform maintenance tasks for the test automation, and lesser time is spent on debugging. A lot of effort has been put into get the logs easily read.

Logs are saved to a testRunLogFolder in the baseLogFolder specified in the settings. The test run log folder is named from the time it ran and the test set name.

`20160923_165101_se.claremont.homepage.admintests`

There are several types of logs and the information in the logs depend on the situation. Generally a lot of data is assessed but only relevant data is displayed.

Screenshots taken during test run, and other debugging info, is also saved to the test run log folder.

## Test summary report

The test summary report is produced as the last step of a test run, but only if two or more test cases has been run. Running a single test case is assumed to be a script debugging activity, and a summary report makes minimal sense if only one test case is run.

The summary report is always saved to the testRunLogFolder in the baseLogFolder specified in the settings. It always has the same name:

'_summaryReport.html'

The underscore character in the report name is there to make sure the summary is always on top if the folder content is listed in alphabetical order.
The summary report always shows a **statistics **summary of the test cases executed and a **listing** of the results of each test case - with links to the test case logs.
If **known errors** are registered for test cases or test sets in the test run they are displayed as encountered (marked with yellow color) if encountered, or listed as not encountered - and possibly fixed - bugs if not encountered.
**New errors** are displayed in their own section - with the test cases where they were encountered as well as links to the test case logs.

## Test case logs

There are two types of test case logs. One is purely text based. It is used to print output to console, for ease of debugging from an IDE. The other is HTML based for a friendlier format and to be able to present test results better. Both log types are saved in the testRunLogFolder that is created in the baseLogFolder the beginning of a test run.

The test case logs includes **test data** used during execution, timestamps and log rows. If **known errors** are encountered during execution these are marked separately.

If **screenshots** are taken during test execution a thumbnail picture of the screenshot is displayed in the HTML log. On mouse-over it gets slightly larger, and if it is clicked it is opened in full size in a new browser window or browser tab.

## Log level usages explained
* `Info 	               is for relevant contextual information`
* `Verification passed	       is used when a verification is performed with result deemed as ok`
* `Verification failed         is used when a verification is performed with result with a deviation from expected oracle`
* `Verification problem	       is used when a verification couldn't be performed, for some reason`
* `Executed	               is for actions performed. Generally used for navigation description`
* `Execution problem	       is used when execution of an action could not be carried out`
* `Framework error	       is when an unhandled exception occurs`
* `Deviation extra info	       is complimentary information for debugging purposes when a deviation from expected behavior occurs`

Debug log posts are considered unimportant if the test case is passed and are suppressed when creating the test case logs if execution and all verifications are successful.
***
# Implementing a test class

Test classes is the runner entity of a collection of test cases. In this framework the test classes generally extend the TestSet class in order to get full logging possibilities.

The syntax of the test runner (for example JUnit) is fully usable in a test class. An example of a test class would be:


public class DemoTests extends TestSet {
    @Rule public TestName currentTestName = new TestName();
    private DemoTestActions app;

    @Before
    public void testSetup(){
        startUpTestCase(currentTestName.getMethodName());
        app = new DemoTestActions(currentTestCase);
        name = this.getClass().getSimpleName();
    }

    @After
    public void testTearDown(){
        wrapUpTestCase();
    }

    @AfterClass
    public static void ClassTearDown(){
        CliTestRunner.testRun.htmlSummaryReport.evaluateTestSet(CliTestRunner.testRun.currentTestSet);
        CliTestRunner.testRun.htmlSummaryReport.writeReport();
    }

    @Test
    public void dummyTest1(){
        app.logIn();
        app.logOut();
    }
}
It might be worth noting that the technology specific classes of the test automation is being kept away from the test class. Instead this is used in the test action class.

## Implementing test cases

A test class can consist of many test cases. The test case is run to completion, or until some error that is considered to severe to continue is encountered. If a test case is interrupted so severely that it can't continue it will be closed down and reported before the execution of the next test case will be performed.

Test cases are marked with the '@Test' keyword of the test runner (JUnit) in order to be able to be discovered as tests by the runner.
`@Test
public void dummyTest1(){
    app.logIn();
    app.logOut();
}`
The convention of using _app _as the test action object instance eases for non-programmers to implement test cases since the auto-completion feature of modern IDEs is very helpful to know what to do.

# Implementing a test actions class

Since several test cases might share test steps it is beneficial to gather the test steps as test actions in a test actions class for the application under test.

An example of a test actions class can be seen below. This class also utilizes a separate navigation mechanism class in order to keep the test actions short and reduce code maintenance. The navigation mechanism class also has the benefit of turing navigation into a pattern, making logging more consistent and thorough. It also makes test execution robust since checks for correct application state can be implemented with ease.
`class DemoTestActions {
    final WebInteractionMethods web;
    final DemoNavigationMechanism nav;
    final TestCase testCase;


    public DemoTestActions(TestCase testCase){
        this.testCase = testCase;
        web = new WebInteractionMethods(testCase);
        nav = new DemoNavigationMechanism(web);
    }

    public void logIn(){
        nav.navigateToLoginPage();
        web.click(DemoLoginPage.loggaInButton());
        web.verifyTextOnCurrentPage("Logged in");
    }

    public void logOut(){
        nav.loggedIn();
        web.click(DemoLandingPage.loggaUtButton());
        web.verifyTextOnCurrentPage("Logged out");
    }
}
 `
Inside the test actions class technology specific commands are issued and most verifications are being made.

The test actions class should be able to keep package-private in most cases.

# Adding a known error

It's annoying having the test automation solution reporting deviations from expected results when you know about the error already.
Known errors can be added to both test cases and test sets. Known errors are treated differently than errors that has not been entered as known errors (un-registered deviations are considered 'new errors'). The easiest way is to add it directly in the test description.
`
         @Test
         public void testCaseNumber1() {
              currentTestCase.addKnownError("My pages cannot yet be opened.", "The current page title was expected to be 'My pages', but was*");
              ...
         }
`
If this error is triggered (all the stated pattern strings are found on testCaseLog rows for the test case) the test case is considered to have triggered a known error.

_Known errors can also be stated for full test sets:_
`
      public class DemoTests extends TestSet {
          DemoTestActions demoTestActions ;

          @BeforeClass
          public void ClassInitialize(){
              addKnownError("My pages cannot yet be opened.", "The current page title was expected to be 'My pages', but was*");
          }
 `
***
###Note:

Matching of log rows are being compared with the pure text output found in the standard output as well as the pure text based test case log file found in the log folder for the test case. It is NOT being done towards the HTML based logs at the moment.

Matching only occur in testCaseLog post entries containing erroneous messages. Log rows are considered erroneous if they fall into the following testCaseLog levels:

* Verification failed
* Verification problem
* Execution problem
* Framework error
***

# Using the command line interface

A command line interface is provided with this solution. For some instances this might be helpful for continuous integration and continuous deploy purposes.

The runnable jar file that can be produced from the solution can be used in a few different ways.

If used straight off it will run the test classes provided as arguments.
_Example:_


        `C:\>java -jar autotest.jar MyTestClass.class`

However, any argument containing an equal-sign ('=') will be treated as a test run parameter. If a test run parameter with the same parameter name exist in the test run settings file the given parameter value will be used instead of the one in the file.
_Example:_
 `C:\>java -jar autotest.jar MyTestClass.class emailRecipients=firstname.lastname@company.com,firstname2.lastname2@company.com`
If the word '**diagnostics**' is encountered among the arguments this will trigger a self-check by running both the unit tests and the smoke tests checking the installation environment (read ability for file locations and so forth).

If the jar is invoked without parameters, or with parameters like 'help' or 'man' a short help text will be displayed.

# Position based object identification

In some systems it's hard to identify elements from for example id's - either from developer laziness or from technology obstacles. Hence TAF contains a mechanism for identifying elements from their relative position to other elements, based on their location in the GUI.

An exampleof how this could be applied would for example be:

`PositionBasedIdentificator.fromAllTheElements(elementsInWindow("Demo")).keepElementsOfType("button").atTheSameHeightAs(Button_Start).theObjectMostToTheLeft();`
This mechanism always starts with a collection of elements, narrowing it down until a solid identification can be performed.

Of course this identification mechanism is slower than most other identification mechansims and should therefore only be used when really nessesary.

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

# Packages in framework

The framework code has been divided into packages for ease of understanding.
_Packages_:
`se.claremont.autotest.common	Core functionality of the framework. Logging, test entities, management of known errors.
se.claremont.autotest.support	Optional methods for data management, static methods and debugging.
Driver glue code	A package for each driver. For example 'se.claremont.autotest.webdrivergluecode'.
Technology/interface support packages	A package to enable access to each technology or interface type. For example 'se.claremont.autotest.websupport'`

Current dependencies

Several dependencies are used in the solution. These are referenced via the maven pom-file.

# Current dependencies include:
`
* JUnit	Test runner.
* Selenium WebDriver	Driver for web based systems. Chosen for multi-browser support.
* OkHttp3	HTTP driver, for REST interface support.`

***

# Web testing with TAF

One of the key areas for TAF is the web testing part. TAF for web has been developed with robustness and precise and valuable logging in mind.

## Key concepts

### Replacable driver

Currently Selenium WebDriver is used as a driver. The primary motivator behind the choice of Selenium is that it is versatile, supports many browsers, has an active community, is comprehensive, is easy to find competence around. However, since implementation of methods are based upon the GuiDriver interface and the DomElement class rather than the WebElement class of Selenium itself, makes it easier to substitute the driver, should the need arise.

### Separation of method intent by naming convention

Methods for interaction with web are generally divided into a few sub-groups, depending on their intent.

* Navigation methods. Methods like for example click(), selectInDropDown(), selectRadioButton() are performed as step in a flow. They generally log to the log levels EXECUTED and return void.
* Execution flow control. Methods like isEnabled(), isDisplayed() or getText() generally return boolean or String, and only log to the debug log level. They are used to control the flow of execution.
* Verification methods. Methods containing the word verification generally return void and log to VERIFICATION_PASSED or VERIFICATION_FAILED log levels. If the check cannot be performed additional information is logged to the VERIFICATION_PROBLEM log level.
When things do not go as expected, screenshots are saved, as is the html source of the current page. If the error is severe enough for valid continued testing the execution is ended for the rest of the test case.

### Ease of getting started

The method called mapCurrentPage() can be inserted into any script. It is useful for creating page objects for new pages. It parses the source code of a page and produces the DomElement object declarations it can identify on the current page. These are saved to a file and can be copied into any page class.

### Technical test information with a single line of code

One of the main concerns for multi-browser support is that different browsers treat html errors differently. With the verifyCurrentPageSourceWithW3validator() method the page source of the current page is validated with the W3C validator service through a REST call in the background. You can choose if the report should be verbose (including errors, information and warnings), or not (including only errors).

### Versatile execution by executing javascripts

Web technologies are developing fast. As one resort TAF has the mechanism to execute javascript directly in the test run, on the page you are corrently interacting with. This is done via the method executeJavascript(). 
_Example_:
 `web.executeJavascript("document.findElementById('demoStrangeRadioButton').innerHTML = 'changed'");`
***
# REST testing with TAF

One of the most common methods for communicating between systems or between parts of a system is through REST. It is a stateless HTTP mechanism for transfering data. Almost all REST based communication has XML or JSON as data formats.

Since REST is HTTP based (a protocol created for text transfering) it uses the PUT, GET, POST, or DELETE methods of the HTTP protocol to insert, update, query or delete data in the service at the other end.

TAF utilizes the third party library OkHttp3 for HTTP support and the JSON library of Java itself for JSON management. The choice of OkHttp3 was based on it's ease of implementation, and for it being quite light-weight. The choice of JSOn library was out of laziness.
***

# Closing remarks

## Attributions

This framework was developed and is being maintained by **Claremont AB**.


## References and other documentation

Method documentation can be generated from comments in the code.
Example documents and code samples can be found within this project.
An introduction to the framework is being developed.
Sample logs, suggested implementation strategy, driver suggestions and so forth may be requested.
