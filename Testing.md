# Overview of how JUnit tests were developed for the Training Service.
* The Training Service is currently utilizing JUnit 5 for unit testing, incorporating Mockito, in order to mock data and method calls to isolate testing to the specific method calls being tested.
* The controllers also incorporate WebTestClient in their unit testing to make sure that the end points are set up correctly.
* Postman was used for integration testing, to ensure that each HTTP request accesses the correct database information, and returns it in the desired form.