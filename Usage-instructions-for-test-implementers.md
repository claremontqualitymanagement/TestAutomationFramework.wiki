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
