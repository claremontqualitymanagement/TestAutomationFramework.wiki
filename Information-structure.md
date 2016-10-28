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
