![image](https://github.com/knowlesy/AZ400/assets/20459678/55399fe9-60d2-41ae-abfc-f44b95981307)

fault tolerance
Failures in large mission-critical systems can result in significant monetary losses to all parties concerned. The very nature of cloud computing systems is that they have a layered architecture. Thus, a fault in one layer of the cloud resources can trigger a failure in other layers above, or hide access to the layers below.

Profiling and testing
Load and stress testing cloud resources in order to understand possible causes of failure is essential to ensure the availability of services. 

Over-provisioning is the practice of deploying resources in volumes that are larger than the general projected utilization of the resources at a given time. 

Critical system components can be duplicated by using additional hardware and software components to silently handle failures in parts of the system without the entire system failing. Replication has two basic strategies:

* Active replication, where all replicated resources are alive concurrently and respond to and process all requests. This means that for any client request, all resources receive the same request, all resources respond to the same request, and the order of the requests maintains state across all resources.
* Passive replication, where only the primary unit processes requests, and secondary units merely maintain state and take over once the primary unit fails. The client is only in contact with the primary resource, which relays the state change to all secondary resources. The disadvantage of passive replication is that there may be either dropped requests or degraded QoS in switching from the primary to the secondary instance.

* N+1: This basically means that for an application that needs N nodes to function properly, one extra resource is provisioned as a fail-safe.
* 2N: At this level, one extra node for each node required for normal function is provisioned as a fail-safe.
* 2N+1: At this level, one extra node for each node required for normal function, and one additional node overall, is provisioned as a fail-safe.

Checks and monitoring
* Ping-echo: The monitoring service asks each resource for its state and is given a time window to respond.
* Heartbeat: Each instance sends status to the monitoring service at regular intervals, without any trigger.


Cloud services need to be built with redundancy and fault tolerance in mind, as no single component of a large distributed system can guarantee 100% availability or uptime.

All failures (including failures of dependencies in the same node, rack, datacenter, or regionally redundant deployments) need to be handled gracefully without affecting the entirety of the system. Testing the ability of the system to handle catastrophic failures is important, as sometimes even a few seconds of downtime or service degradation can cause hundreds of thousands, if not millions, of dollars in revenue loss.


The need for load balancing in computing stems from two basic requirements: First, high availability can be improved by replication. Second, performance can be improved through parallel processing. 