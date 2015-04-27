This tutorial shows how to create a simple application that uses Ratel mechanisms. 

# Downloading
All Ratel artifacts are available in the [[maven central|http://search.maven.org/]] repository, so maven will download them for you automatically, as soon as add a dependency to you project.  The only exception to this rule is a ratel-server which is released as a separate executable jar. You can download the ratel server from here:
[[http://search.maven.org/#artifactdetails%7Ccom.payu.ratel%7Cratel-server%7C1.2.3%7Cjar]] (please note the version number in the url).  

# Starting the server
Once you downloaded it and saved to your disc, you can run the server in the console:
```bash
java -jar ratel-server-<version>.jar
```
As the server is up running, we can create and run our first distributed system:

# Implement a service
In this example we will implement a service with use of spring boot. First, we create appropriate pom.xml with dependendencies to spring boot and ratel:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	
	<modelVersion>4.0.0</modelVersion>
	<groupId>com.payu.ratel</groupId>
	<artifactId>ratel-examples</artifactId>
	<version>1.2.4-SNAPSHOT</version>
	<packaging>jar</packaging>

	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
			<version>1.2.0.RELEASE</version>
		</dependency>
		<dependency>
			<!-- Import dependency management from Spring Boot -->
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-dependencies</artifactId>
			<version>1.2.0.RELEASE</version>
			<type>pom</type>
			<scope>import</scope>
		</dependency>
		<dependency>
			<groupId>com.payu.ratel</groupId>
			<artifactId>ratel-core</artifactId>
			<version>${project.version}</version>
		</dependency>
	</dependencies>
</project>

``` 

Now, let's assume that we want to have a service with such a contract:

```java
public interface CalculatorService {

  int add(int a, int b);
  
  int divide(int a, int b);
}
```
We implement it and put @Service and @Publish annotations on the implementation:
```java
@Publish
@Service
public class CalculatorServiceImpl implements CalculatorService {

  public int add(int a, int b) {
    return a + b;
  }

  public int divide(int a, int b) {
    return a / b;
  }
```