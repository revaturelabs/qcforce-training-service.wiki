# Overview of how JUnit tests were developed for the Training Service.
* The Training Service is currently utilizing JUnit 5.
* When testing service methods and repositories, use Mockito to mock the service classes and repository interfaces and thus verify whether the service methods and repository methods return the correct objects.