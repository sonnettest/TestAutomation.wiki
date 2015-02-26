* There should not be any static sleep i.e. thread.sleep();.
* Test Scripts are built such that it can be reused for TDD and BDD approach.
* Test case steps including verifications are built modular (functions / methods) and maintained in a separate class.
* Test data maintained externally should be accessible to all functions / methods.
* Driver scripts will have tests that invokes methods maintained in another class
* Driver scripts will have unit testing framework standards / annotation.

### Design Consideration
Unit Testing framework like JUnit, TestNG will be used to achieve the following benefits.
* Each @test will be mapped to a test-case.   User can categorize, group the test based on the requirement.
* Each test case can have duplicated steps (methods maintained in a different class) that runs with different sets of data.
* Each test should start with navigating from home page and ends with navigating back to home page.
* In case a test fails, browser should be closed and reopen automatically to run subsequent tests from home page.
