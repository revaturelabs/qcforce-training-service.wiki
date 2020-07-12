# The Purpose for Every application.yml Property

## 1. Server Properties
* **port**: custom port for the Training Service
## 2. Spring Configuration Properties 
* **application**: 
    * **name**: The name of the application. This is set so that that one can register the application for Eureka registration.
* **[rabbitmq](https://www.rabbitmq.com/#getstarted)**:
    * **host**: the host URL for the RabbitMQ instance that was set up
    * **port**: the port that is set for the RabbitMQ instance when setting up RabbitMQ messaging queues 
    * **username**: the username for the RabbitMQ account
    * **password**: the password for the RabbitMQ account
    * **queue-listener**: the name of the messaging queue that the Training Service is consuming Caliber batch data from
* **datasource**:
    * **driverClassName**: the driver class name for the relational database being used
    * **url**: the URL for the database instance that is used to connect to the database. For AWS, this is now as the hostname or **endpoint**.
    * **username**: the username that was configured for the RDS database
    * **password**: the password that was configured for the RDS database
* **jpa**:
    * **properties**:
      * **hibernate**:
        * **dialect**: given the RDS database being used, one states the language (or dialect) being used for querying (such as MySQL or PostgreSQL).
## 4. Eureka Properties 
* **client**:
  * **registerWithEureka**: true - Indicates whether or not this instance should register its information with eureka server for discovery by others. In some cases, you do not want your instances to be discovered whereas you just want do discover other instances.
  * **fetchRegistry**: true - Eureka clients fetch the service registry from the Eureka server so it can discover other services and communicate with them. 
  * **service-url**:
    * **defaultZone**: string fallback value that provides the service URL for any client that does not express a preference
* **instance**:
    * **hostname**: ${HOSTNAME:${spring.application.name}}
    * **preferIpAddress**: false
    * **[instanceId](https://user-images.githubusercontent.com/56474640/87254867-fdf14a80-c453-11ea-8ede-2c7d75657334.png)**: ${spring.application.name}:${vcap.application.instance_id:${spring.application.instance_id:${random.value}}}:${server.port}