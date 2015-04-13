Registry server is a central service that gathers and provides information about all instances of services running in the system. Te principal goal of the registry server is to allow location-transparent communication between different applications in the distributed system.  

![client->ratel->server](http://yuml.me/diagram/scruffy/class/[FooClient]discover-%3E[Ratel%20Server],%20[FooServer]publish-%3E[Ratel%20Server],%20[FooClient]-%3E[FooServer])


Ratel provides two implementations of the registry server:
* lightweight, single node, in-memory [[Ratel server|Ratel-registry-server]] 
* Fault-tolerant, highly available [[Apache Zookeeper|https://zookeeper.apache.org/]] server.