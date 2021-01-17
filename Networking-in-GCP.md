A project: 
* contains networks(up to 5 by default)
* networks can be shared/peered

A network:
* global and spans all available regions
* contains subnetworks
* type: 
        1. default -> one subnet per region, default firewall rules
        2. auto mode -> default network, one subnet per region, fixed /20 subnetwork, expandable to /16
        3. custom mode -> you are in control of all IP ranges, expandable to any RFC 1918 size

Auto mode network can be transformed into the custom mode if you want to be in control of the IP ranges. It's one way. 
In the same network, two VMs communicate over internal IPs even though they are in different regions. If the VMs are not in the same network they communicate over external IPs even though they are in the same region.
Subnets are regional. A subnet is an IP address range. Four IPs in the range are reserved(network, gateway, the second last, and the last called broadcast).

Subnets can be expanded, but can not be shrunk and should stay in RFC 1918 space.
Ip Addresses are internal and external. 

IAM roles: primitive, predefined, custom.

Primitive: owner, editor, viewer, billing administrator

Network viewer: read-only access to all networking resources
Network admin: permissions to create, modify, and delete networking resources except for firewall rules and SSL certificates
Security admin: permissions to create, modify, and delete firewall rules and SSL certificates. 

Shared VPC: allows an organization to share resources from different projects to a common VPC network. One project is the host project and can attach one or more other service projects to it.
Roles: Organization Admin, Shared VPC Admin, Service Project Admin

Organization Admin provides Shared VPC Admin(enabled shared VPC for host project, attaches services projects).
Service Project Admin should have a compute instance admin role. Can create resources in shared VPC like VM instances, instance templates, and groups, static internal IP, load balancers. 

First, an Organization Admin nominates a Shared VPC Admin. The Shared VPC Admin then enables shared VPC for the host project and delegates access to some or all subnets of the shared VPC network by granting the Network User role. Finally, the Network User creates resources in his/her Service Project.

Shared VPC is a centralized approach to multi-project networking because security and network policy occur in a single designated VPC network.

HTTP(S) load balancing: global load balancing, http on port 80 or 8080, https on port 443, supports IPv4 and IPv6, autoscaling
Cloud Armor works with HTTP(S) load balancer in order to prevent DDoS attacks. 

MTU(Maximum Transmission Unit) - 1460 bytes

