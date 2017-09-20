# Parallel test execution

Sometimes you want to shorten test execution time by running your tests in parallel. TAF enables this by having four different run modes. 
* Sequential run (default)
* Running test classes in parallel
* Running test methods in test classes in parallel, but classes in sequence
* Running tests in a thread pool with a fixed number of concurrent threads

The execution mode is set by setting the TestRun Settings value called PARALLEL_TEST_EXECUTION_MODE. It's mainly aimed at being set from the CLI interface, but should be able to run programatically, or set in the runSettings.properties file as well (like any run setting).

Accepted values are:
* PARALLEL_TEST_EXECUTION_MODE=none    (default, giving sequential execution)
* PARALLEL_TEST_EXECUTION_MODE=classes (execution by classes in parallel)
* PARALLEL_TEST_EXECUTION_MODE=methods (execution by methods in parallel)
* PARALLEL_TEST_EXECUTION_MODE=true    (same as 'methods')
* PARALLEL_TEST_EXECUTION_MODE=false   (same as 'none')
* PARALLEL_TEST_EXECUTION_MODE=4       (any number will state the maximum number of concurrent execution threads in the threadpool)
* PARALLEL_TEST_EXECUTION_MODE=1       (same as 'none')

The threadpool mechanism was initially developed for ease of use of for example Selenium Grid setups, but should be useful for other purposes as well.


