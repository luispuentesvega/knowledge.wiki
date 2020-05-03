# VPC

* To enable control of resources by respective accounts in a VPC, subnet can be shared.
* By default, Instance launched in non-default subnet has a Private IPV4 address
* VPC Limits: 5 VPC per region, 200 subnets per VPC, 5 IPV4 CIDR blocks, 1 IPV6 CIDR blocks per VPC
* **Private Link** is a highly available, scalable technology that enables to privately connect your VPC to supported AWS Services
* Data transfer within the same availability zone is free irrespective of account ownership of the communicating resources.
* Subnet is a range of IP addresses in VPC
* Security Group is Stateful, any changes applied to an incoming rules is automatically applied to an outgoing rule.
* Network ACL is Stateless changes applied to incoming will not be applied to Security Group.
* Let's say that you have a web server on your EC2 instance listening on port 80. If you allow inbound connections to that port in your security group, you can successfully access it even though you haven't explicitly allowed the outbound communication in the other direction. That's thanks to the stateful nature of the security group. Now imagine that you open up for port 80 inbound in the Network ACL instead. Since the Network ACL is stateless, you will be able to reach the server, but the response from the server will not get back to you unless explicitly allowed in the outbound section of the Network ACL configuration.


## Links
* [Quiz](http://www.carbonrider.com/2019/11/20/20-aws-vpc-questions/#more-1858)