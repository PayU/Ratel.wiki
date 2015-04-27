# Ratel test context
Ratel comes with a simple support for JUnit tests. It introduces a concept of [[RatelTestContext|https://github.com/PayU-Tech/Ratel/blob/master/test-utils/src/main/java/com/payu/ratel/tests/RatelTestContext.java]] that is available during test execution and:
* Guarantees that there's a running [[Registry server]] that allows you to register or unregister instances of any service during  test execution
* Allows you to declaratively start certain services before test method is executed
* Allows you to imperatively start or stop services during test execution. 

Test support is implemented in module [[rate-test-utils|https://github.com/PayU-Tech/Ratel/tree/master/test-utils]]

# Examples
Say that you need to integration-test interaction between two services CallingService and CalleeService. First, adda a dependency to pom.xml of your module with tests:
```xml

	<dependency>
            <groupId>com.payu.ratel</groupId>
            <artifactId>ratel-test-utils</artifactId>
            <version>${project.version}</version>
            <scope>test</scope>
        </dependency>
```

Then you can write your test like that:
```java

@RunWith(SpringJUnit4ClassRunner.class)
@RatelTest(registerServices={CallingSreviceConfiguration.class, CalleeServiceConfiguration.class})
public class MyTest {

    @Discover
    private CallingService callingService;

    

    @Test
    public void callerShouldCallCallign() throws Exception {
         ...
         callingService.callCaller(...);
```

Adding a [[@RatelTest|https://github.com/PayU-Tech/Ratel/blob/master/test-utils/src/main/java/com/payu/ratel/tests/RatelTest.java]] annotation on your test run with SpringJUnit4ClassRunner guarantees that a [[in-memory registry server|Ratel-registry-server]] is started and all services configured by configurations given in the registerServices attribute are started in separate contexts registered in this registry and they communicate via [[Ratel transrport|Conventions]]. 

If you need a load-balancing in your test, just add multiple instances of the same configuration:
```java
@RatelTest(registerServices={CallingSreviceConfiguration.class, 
   CalleeServiceConfiguration.class, 
   CalleeServiceConfiguration.class, 
   CalleeServiceConfiguration.class})//3 instances of CalleeService will be available for the test.
```

If you need to control lifecycle of your service imperatively in your code, just inject RatelTestContext to your test and use it:
```java
@RunWith(SpringJUnit4ClassRunner.class)
@RatelTest(registerServices={CallingSreviceConfiguration.class})
public class MyTest {

    @Discover
    private CallingService callingService;

    @Autowire
    private RatelTestContext ratelTestContext

    @Test
    public void callerShouldCallCallign() throws Exception {
         ratelTestContext.startService(CaleeServiceConfiguration.class);
         ratelTestContext.waitForServicesRegistration(CaleeService.class);  
         ...
         callingService.callCaller(...);

```


