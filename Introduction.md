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

