
## Smoke Testing:
Testing the core functionality, smoke testing is also called **build verification testing**. Finer details of the functionality are not covered in smoke testing.
If core functionality(workflow) is affected there is no point in testing further. It is a subset of regression testing. It is performed on **initial builds**. 

example: 
* In Gmail compose and send an email.
* GUI is responsive after the new launch.

##  Sanity Testing:
 It tests with the new features if there are any bugs introduced or tests the bug fixes in the build. It is performed on **builds that come after regression testing(stable builds)**. It is shallow testing usually performed due to time constraints.

## Regression Testing:
Testing each part of the application in-depth. It is scheduled for the weekly and monthly release of the application. 

## Functional Testing: 
 Testing done based on user stories: verification.
## Acceptance Testing: 
Testing based on customer requirements: validation.

## Non-functional Testing reference:
 https://medium.com/edureka/functional-testing-vs-non-functional-testing-a08bc732fbdd

Severity: It defines how much impact a bug has on the application functionality. <br />
Priority: It defines how fast a bug needs to be fixed. <br />
## Test Data preparation: 
To effectively test the application in time, we use the below technique to prepare test data.
* Boundary value analysis: Only boundary values are checked like 0,1,5,10,11 for accepted values is in range [1,10]
* Equivalence Partitioning: Partitioning values like a set and picking a single value from it to test.

For example to test for only alphabets accepted for a string field with a size max of 5 and min 1:
* Boundary value analysis: 
1. [A,Z,a,z,m] with size 5 -valid
1. [A,Z,a,z,m] with size 1 -valid
1. [A,Z,a,z,m] with size 6-Invalid
1. white space string with spaces 0 or  5(" ") -Invalid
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
Waits are dynamic it will doesn't wait for a whole given time if it finds the element it will move on to the next line.<br />
https://selenium-python.readthedocs.io/waits.html#implicit-waits.<br />
Implicit is a global wait, mixing implicit and explicit will result in more wait time. First implicit wait is applied and then the explicit wait
is applied.

### Explicit wait
It is applicable for only a particular element for a given condition.
It reduces the execution time 

### Example:
`wait = WebDriverWait(driver, 10)`
`element = wait.until(EC.element_to_be_clickable((By.ID, 'someid')))`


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


## API Testing:

**Verbs:**

**GET** - To get the requested data with some identifier and filters.<br />
**POST** - To create a new record in DB, if we provide any identifiers it will create with it else it will generate a identifier. when same data is send for record creation, based on code logic if allowed we can create a duplicate record with a unique identifier.<br />
**PATCH** - To update a record in DB where only field/fields need to be updated is enough, if the identifier we send in the request is not present in DB error response is thrown.<br />
**PUT** - It will create a new record if the provided identifier doesnt exist, if the identifier exist it will update the record. We need to send whole body in the request not just the field which need to be updated.<br />
**DELETE** - To delete the record for given identifier.

**Detail Link used for reference:** https://learning.postman.com/docs/sending-requests/requests/
Authentication: Authentication involves confirming the identity of the client sending a request.
Authorization: Authorization involves confirming that the client has permission to carry out the endpoint operation.

**Referece doc for api url formation:** https://swagger.io/docs/specification/2-0/api-host-and-base-path/
![image](https://user-images.githubusercontent.com/35843851/174624528-f2cc5290-fbd9-4afa-bcbd-16c6f0b77d24.png)

**Json** is javascript object notation used of **request and response body** in API. Reserved characters and can not be used in JSON and must be properly escaped to be used in strings. https://www.tutorialspoint.com/json_simple/json_simple_escape_characters.html

**Header:** Has information in key value pair like content-type which defines how response to be processed, authenitication, cookies.




