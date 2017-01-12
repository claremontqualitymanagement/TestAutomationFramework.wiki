TAF is highly customizatiable, but this requires a settings management mechanism that is both robust and versatile. The run settings parameters are global for the whole test run (compare this with the TestCaseData that has a scope of individual test cases).

# Parameter value setting sequence
In TAF the settings can be overridden in numerous ways, and the value depend on the sequence of parameter value setting - as explained below.

1. Default settings are loaded upon test start
2. If a runSettings.properties file reside in the base report log folder the settings in this file is being used instead of default values if the property name is the same.
3. If a test run is started from the command line interface, and any of the argument has an equal sign in it ('=') this is interpreted as a settings parameter - and overrides any previous value for parameters with the same name.
4. Any runtime update of a parameter through TestRun.settings.setValue(<parameter name>, <parameter value>); method or the TestRun.settings.setCustomValue(<parameter name>, <parameter value>); updates the existing parameter value.

# Default parameters
Current default parameters can be divided into different categories:
## Logging settings
* Report log folder
* Log folder for test run
* Path to custom report top logotype image
* HTML reports link prefix
The 'HTML reports link prefix' might be worth explaining. This parameter is putting the 'file://' prefix to any link in the HTML based reports (test case log reports contains links to screenshots, HTML source and so forth and summary report contains links to test case reports). If this is set to 'http' instead, or to 'https', the usage is better suited if the Report log folder resides on a web server.

The Report log folder is set to a TAF folder in the home folder of the executing user as default.

The 'Log folder for test run' settings is set automatically by the system. 

## Summary report emailing settings
* Email sender address
* Email accound user name
* Email account user password
* Email server address
* Email server port
* Email send method (SMTP or GMAIL)
* Report email recipients

## Execution environment settings
* Path to PhantomJS binary
* Path to Firefox browser binary

# Custom settings parameters
You can easily enter your own run settings parameters by using the TestRun.settings.setCustomValue(<parameter name>, <parameter value>), and reading it by using TestRun.settings.getCustomValue(<parameter name>).
