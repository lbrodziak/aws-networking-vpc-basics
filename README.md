# Build a Virtual Private Cloud

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-vpc)

**Author:** Łukasz Brodziak  
**Email:** lukasz.brodziak@gmail.com

---

## Build a Virtual Private Cloud (VPC)

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-networks-vpc_2facf927)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC or Virtual Private Cloud is a separate network inside lcoud environment. It is useful to make resources private but also helps to control which resources are publicly available.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to create subnets and internet gateway.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was that it would be so easy to complete

### This project took me...

This project took me around 40 minutes to complete.

---

## Virtual Private Clouds (VPCs)

VPCs are special resources that help make other resources private. Without VPCs resources would exist in one large open space. This would make them available to everyone.

There was already a default VPC in my account ever since my AWS account was created. This is because certain AWS resources like EC2 require a VPC in order for them to be created an run.

To set up my VPC, I had to define an IPv4 CIDR block, which is a way to assign a whole block of IP addresses, kind of like creating a zone/area in a city.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-networks-vpc_2facf927)

---

## Subnets

Subnets are separate areas within a network. Subnets help with securing the resources in the network by grouping them into separate areas. There are already subnets existing in my account, one for every availability zone in chosen region.

Once I created my subnet, I enabled auto-assign public IPv4 addresses. This setting makes sure that each resource in the subnet will get automatically a public IPV4 address so that it will be accessible from the internet.

The difference between public and private subnets is that public subnets can communicate with external networks and private subnets are used for resources that are internal and don't have to be publicly accessible. For a subnet to be considered public, it has to be connected to internet gateway.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-networks-vpc_157c4219)

---

## Internet gateways

Internet gateways connects your city (VPC) and the outside world (internet).
Internet gateways are key to making applications available on the internet. By attaching an internet gateway, your instances can access the internet and be accessible to external users.

Attaching an internet gateway to a VPC means resources in your VPC can now access the internet. If I missed this step I wouldn’t be able to connect to my resources from the outside.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-networks-vpc_4ae90410)

---

## Using the AWS CLI

VPC resources could also be created with CloudShell, which is shell in your AWS Management Console, which means it's a space for you to run code. The awesome thing about AWS CloudShell is that it already has AWS CLI pre-installed. CLI is a software that lets you create, delete and update AWS resources with commands instead of clicking through your console.

To set up a VPC or a subnet, you can use the command create-subnet Make sure to avoid errors by including vpc id and CIDR block.

Compared to using the AWS Console, an advantage of using commands is speed and versitility. An advantage of using the Console is that in the beginning it is easier to learn and understand what each option means. Overall, I preferred the commands approach.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-networks-vpc_9b2465411)

---

---
