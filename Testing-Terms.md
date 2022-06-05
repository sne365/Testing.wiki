## Smoke Testing:
Testing the core functionality, smoke testing is also called build verification. Finer details of the functionality are not covered in smoke testing.
If core functionality(workflow) is affected there is no point in testing further. It is a subset of regression testing. It is performed on **initial builds**.
example: 
* In Gmail compose and send an email.
* GUI is responsive after the new launch.

##  Sanity Testing:
It is a subset of acceptance testing, it tests new feature if there are any bugs introduced or test the bug fixes in the build. It is performed on **builds that come after regression testing**. 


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