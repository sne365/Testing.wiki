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