TAF is highly customizatiable, but this requires a settings management mechanism that is both robust and versatile.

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
* Path to report top logotype image
* HTML reports link prefix
## Summary report emailing settings
* Email sender address
* Email accound user name
* Email account user password
* Email server address
* Email server port
* Email send method (SMTP or GMAIL)
* Report email recipients

