# VPC

* Enables you to launch AWS resources into a virtual network that you've defined
* To enable control of resources by respective accounts in a VPC, subnet can be shared.
* By default, Instance launched in non-default subnet has a Private IPV4 address
* VPC Limits: 5 VPC per region, 200 subnets per VPC, 5 IPV4 CIDR blocks, 1 IPV6 CIDR blocks per VPC
* **Private Link** is a highly available, scalable technology that enables to privately connect your VPC to supported AWS Services
* Data transfer within the same availability zone is free irrespective of account ownership of the communicating resources.
* Subnet is a range of IP addresses in VPC
* Security Group is Stateful, any changes applied to an incoming rules is automatically applied to an outgoing rule.
* Network ACL is Stateless changes applied to incoming will not be applied to Security Group.
* Let's say that you have a web server on your EC2 instance listening on port 80. If you allow inbound connections to that port in your security group, you can successfully access it even though you haven't explicitly allowed the outbound communication in the other direction. That's thanks to the stateful nature of the security group. Now imagine that you open up for port 80 inbound in the Network ACL instead. Since the Network ACL is stateless, you will be able to reach the server, but the response from the server will not get back to you unless explicitly allowed in the outbound section of the Network ACL configuration.
* A route table contains a set of rules, called routes, that are used to determine where network traffic is directed.
* An internet gateway is a horizontally scaled, redundant, and highly available VPC component that allows communication between instances in your VPC and the internet. It therefore imposes no availability risks or bandwidth constraints on your network traffic.
* A VPC endpoint enables you to privately connect your VPC to supported AWS services and VPC endpoint services powered by PrivateLink without requiring an internet gateway, NAT device, VPN connection, or AWS Direct Connect connection. Instances in your VPC do not require public IP addresses to communicate with resources in the service. Traffic between your VPC and the other service does not leave the Amazon network.
* 



## Links
* [Quiz](http://www.carbonrider.com/2019/11/20/20-aws-vpc-questions/#more-1858)