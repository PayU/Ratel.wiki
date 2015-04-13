Registry server is a central service that gathers and provides information about all instances of services running in the system. Te principal goal of the registry server is to allow location-transparent communication between different applications in the distributed system.  

Basically, registry server provides two elementary functions:
* Service produces can register themselves in the registry with appropriate address
* Service consumers can look-up instances of the service in the registry.
And all that with virtually no shared configuration between the two applications.

This diagram shows how it works:
![sericeProvider->serviceRegistry, client->ServiceRegistry, client->serviceProvider](http://yuml.me/diagram/scruffy/class/[Service Provider{bg:orange}]-1:I am FooService at http&#8725;&#8725;...>[Registry Server], [FooClient]                                                      2:I need FooService ->[Registry Server], [Registry Server]                 3:Find it at http&#8725;&#8725;...                                                          ->[FooClient], [FooClient{bg:orange}]-4:POST http&#8725;&#8725;...         >[Service Provider])

Shortly speaking, the client does not need to know the address of the service provider, it is only [[dependent on its contract|SOA principles]].

But the service registry can be used for other purposes as well. These include:
* [[Performance Monitoring|Monitoring]]
* [[Availabilty Monitoring|Monitoring]]
* [[On-demand scalability|Scalability]]



Ratel provides two implementations of the registry server:
* lightweight, single node, in-memory [[Ratel server|Ratel-registry-server]].
* Fault-tolerant, highly available [[Apache Zookeeper|https://zookeeper.apache.org/]] server.

In mission-critical, highly-available systems, we recommend usage of the Zookeeper server. The Ratel server is recommended for not-so-critical deployments or testing. [[Configuration|Configuration]] page contains details on how to use either of the registry servers with Ratel library.