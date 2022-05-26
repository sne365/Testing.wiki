## [Random Basics to know](https://github.com/sne365/Testing/wiki/Python-for-Testing#random-basics)
 
* **other**: https://stackoverflow.com/questions/51010228/what-does-other-mean-in-python/51010431
* **underscore**: https://www.datacamp.com/community/tutorials/role-underscore-python
* **dunder** Method
* **help()** for docstrings
* **pickling**:  https://medium.com/analytics-vidhya/serializing-and-de-serializing-python-objects-with-pickle-f2b1ec796601
* writing and reading from csv, excel using pandas
* random.sample, random.choice
* **sorted** function will sort the and sends the new list it does work on any iterables, **sort** function will sort the current list
* pass by value is like sending variable to print function
* pass by reference deep copy of the list.
* astric for unpacking iterables

## [UI Automation framework](https://github.com/sne365/Testing/wiki/Python-for-Testing#setup-initial-test-framework-for-ui)
* **pytest framework**
    * **markers:** It will help to run specific test cases with custom marker names- https://docs.pytest.org/en/6.2.x/example/markers.html
    * **Order:** The order marker help to run the test cases in order. Order can be set at a class level which helps to control the flow when running the whole test suite.- https://stackoverflow.com/a/67378592
    * **rerunflake test:** It helps to rerun test cases with a specific number. These are used for test cases that are flaky - https://pypi.org/project/pytest-rerunfailures/
* **Seleniumbase:** Better Web Testing with Selenium and pytest. UI Test cases implementation becomes faster with seleniumbase.- https://seleniumbase.io/
* **logging**- https://www.machinelearningplus.com/python/python-logging-guide/
* writing/reading data into csv- This will help to store the test created data which can be accessed in other testcases-https://realpython.com/pandas-read-write-files/
* **pandas** can be used for keyword-driven testing, knowing loc and iloc concepts helps to get data from excel. Code will be well understood and also reduces the lines of code. https://www.analyticsvidhya.com/blog/2020/02/loc-iloc-pandas/
* assertion: seleniumbase assertion are well enough
* **Screenshots:** SeleniumBase automatically handles common WebDriver actions such as spinning up web browsers and saving screenshots during test failures. refer- https://seleniumbase.io/
* **cross-browser testing:** with the flag `--browser` in the test execution command test cases will run in the desired browser.
* **mobile testing:** with the flag `--mobile` in the test execution command test cases will run mobile device emulator. Device Metrics can also be customized. refer-https://seleniumbase.io/help_docs/mobile_testing/
* **parallel testing:** with cmd `pytest -n <num>` we can achieve parallel running- https://www.tutorialspoint.com/pytest/pytest_run_tests_in_parallel.htm

**How to setup Initial test framework for APIs:**
* **Robot framework**: In simple terms instead of functions we use keywords in robotframework.
* [**Commands to run scripst**](https://baishanlu.gitbooks.io/robot-framework-cn-en-user-manual/content/6appendices/62all_command_line_options.html): 
    * Testcases can be grouped under tags and we can run specific tags like for smoke testing.
 



