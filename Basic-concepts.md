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