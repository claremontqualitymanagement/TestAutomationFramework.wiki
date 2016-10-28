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