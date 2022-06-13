
## Smoke Testing:
Testing the core functionality, smoke testing is also called build verification. Finer details of the functionality are not covered in smoke testing.
If core functionality(workflow) is affected there is no point in testing further. It is a subset of regression testing. It is performed on **initial builds**.
example: 
* In Gmail compose and send an email.
* GUI is responsive after the new launch.

##  Sanity Testing:
It is a subset of acceptance testing, it tests new feature if there are any bugs introduced or test the bug fixes in the build. It is performed on **builds that come after regression testing**. 


## Test Data preparation: To effectively test the application in time, we use the below technique to prepare test data.
* Boundary value analysis: Only boundary values are checked like 0,1,5,10,11 for accepted values is in range [1,10]
* Equivalence Partitioning: Partitioning values like a set and picking a single value from it to test.

For example to test for only alphabets accepted for a string field with a size max of 5 and min 1:
* Boundary value analysis: 
1. [A,Z,a,z,m] with size 5 -valid
1. [A,Z,a,z,m] with size 1 -valid
1. [A,Z,a,z,m] with size 6-Invalid
1. white space string with spaces 0 to 5" " -Invalid
1. [0 and 10000]Numeric values in the field with size 5-Invalid
1. [0 and 100000]Numeric values in the field with size 6-Invalid.... so on

* Equivalence Partitioning: a value from the range is checked 
1. [A-z] with size 5 -valid
1. [A-z] with size 1 -valid
1. [A-z] with size 6-Invalid
1. white space string " " -Invalid
1. [0-10000]Numeric values in the field with size 5-Invalid
1. [0-10000]Numeric values in the field with size 6-Invalid.... so on

## Selenium Waits :
https://selenium-python.readthedocs.io/waits.html#implicit-waits

### Implicit wait: 
It checks for the elements until the given time repeatedly twice a second.
It is applicable to all the lines below it. 
Resulting in more overall execution time or less element finding time resulting in an exception. 

### Example:

1. `from selenium import webdriver`

1. `driver = webdriver.Firefox()`
1. `driver.implicitly_wait(10) # seconds`
1. `driver.get("http://somedomain/url_that_delays_loading")`
1. `myDynamicElement = driver.find_element_by_id("myDynamicElement")`
