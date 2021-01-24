Welcome to the Joanna wiki!

# MultiTenant 

To achieve scale in the cloud, it's common to add more physical instances. This is known as horizontal scaling or scaling out. Consider a web app. To handle more traffic, you can add more server VMs and put them behind a load balancer. Each VM runs a separate physical instance of the web app.

![Multitenancy and horizontal scaling](https://github.com/jjablonskapasternak/azure/blob/main/load-balancing.png)

Any request can be routed to any instance. Together, the system functions as a single logical instance. You can tear down a VM or spin up a new VM, without affecting users. In this architecture, each physical instance is multitenant, and you scale by adding more instances. If one instance goes down, it should not affect any tenant.
