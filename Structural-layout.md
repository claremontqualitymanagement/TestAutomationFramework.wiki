# Intended structural layout
Given that this documentation is included in the code itself, the code itself might be alterable. However, the intended structural layout is described below.

---------------------------- Infoga bild-------------------------------------------------------

The user describes the tests in test specifications. The test specifications consist of test action calls. The test actions make use of GUI elements described in page objects and navigational components that also make use of GUI elements of page objects, but possibly also from test data factories.

The use of these application description components are not mandatory, but encouraged.

The framework makes sure the test runs and the results are reported correctly. The framework make sure the interaction with the GUI elements are carried out by the driver abstraction layer. The driver abstraction layer is simply a layer that makes shifting driver easier when new technologies or test tools come in fashion.

The framework is a component that can be version managed apart from application related code for the system under test.

Application related code are the test part above and the _application description_ part.
