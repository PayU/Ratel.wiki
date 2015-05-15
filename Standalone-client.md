If you want to use a Ratel service client in a specific environment, such as legacy system with no Spring 4+ container, you can construct a standalone client for serviecs registerd by Ratel. In order to do so, use one of factory methods from [[RatelStandaloneFactory|https://github.com/PayU-Tech/Ratel/blob/master/core/src/main/java/com/payu/ratel/client/standalone/RatelStandaloneFactory.java]], like that"

```java

   RatelStandaloneFactory ratelClientFactory = RatelStandaloneFactory.fromZookeeperServer();
   MyService myServiceClient = ratelClientFactory.getServiceProxy(MyService.class);

   myServiceClient.doMyBusinessMethod(...);
```
You can choose from 5 convinient static methods:
```java
RatelStandaloneFactory.fromZookeeperServer(zookeeperAddress);
RatelStandaloneFactory.fromRatelServer(ratelServerAddr);
RatelStandaloneFactory.fromZookeeperServer(); // takes serviceDiscovery.zkHost system property
RatelStandaloneFactory.fromRatelServer(); // takes serviceDiscovery.address system property
RatelStandaloneFactory.fromAnyConfiguration(); // takes one of the above two properties (only one must exist)
```
If you have configured your application with zookeeper or ratel server address then you don't have to specify it explicitly once again. Ratel will figure it out for you.

This produces a [[fully featured|Ratel features]] Ratel service client, 100% equivalent to the one injected with @Discover annotation.