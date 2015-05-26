This page lists all conventions behind Ratel implementation. If you want to find out how things work in detail, you should probably read this page first.
# Discovery method
Ratel implements a [[discovery-by-contract principle|SOA principles]] which means that the only supported way for referring to a service is its contract. We consciously don't support selectors, discovery-by-name convention, etc. In java world contract is a Plain Old Java Interface. Period.

# First interface
When service-providing bean is registered in the service registry, its first implemented interface is used only. This limitation is subject to change and progress on this matter is tracked at issue [[#25|https://github.com/PayU-Tech/Ratel/issues/25]]

# API versioning
At the moment Ratel does not support api versioning. 

# Absolute address of a service
When service is registered, its absolute address is build according to this scheme
http://&lt;value of property jboss.bind.address&gt;:&lt;value of property jboss.bind.port&gt;/<dispatcher servlet's context path>/ratelServices/<name of service first interface>
This is specific solution, that assumes that both jboss.bind.address and jboss.bind.port are set. In the future a more generic solution of generation of the service absolute address will be implemented.

Progress on this issue is tracked in issue [[#26|https://github.com/PayU-Tech/Ratel/issues/26]]

# Hessian as transport
By default Ratel uses efficient binary [[Hessian|http://hessian.caucho.com/]] as a transport protocol, but when you use Ratel, you have no direct dependency to Hessian, so the transport may change in the future and it will require no change in your application