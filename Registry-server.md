Registry server is a central service that gathers and provides information about all instances of services running in the system. Te principal goal of the registry server is to allow location-transparent communication between different applications in the distributed system.  

Basically, registry server provides two elementary functions:
* Service produces can register themselves in the registry with appropriate address
* Service consumers can look-up instances of the service in the registry.
And all that with virtually no shared configuration between the two applications.

This diagram shows how it works:





![sericeProvider->serviceRegistry, client->ServiceRegistry, client->serviceProvider](http://yuml.me/diagram/scruffy/class/[Service%20Provider]-1%3AI%20am%FooService%20at%20http%3A%2F%2Ffoservice1.mydomain.com%3A4040%2Fservices%2FFooService%3E[Registry Srever][FooClient]I%20need%20FooService-%3E[Ratel%20Server],%20[FooService]publish-%3E[Registry%20Server],%20[FooClient]-%3E[FooService])


Ratel provides two implementations of the registry server:
* lightweight, single node, in-memory [[Ratel server|Ratel-registry-server]] 
* Fault-tolerant, highly available [[Apache Zookeeper|https://zookeeper.apache.org/]] server.