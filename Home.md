# InfraAsCode Pyxis Exercise

This project creates the following infrastructure using automation technologies.

![](https://github.com/fpelaezt/pyxis/blob/master/Pictures/InfrastructureDiagram.png)

##  Networking Layer

The networking layer includes the following components:
* VPC
* Availability Zones
* IGW
* NAT Gateway

This was achived by creating a CloudFormation template. The template file can be located in the following link: [NetworkStackPyxis](https://github.com/fpelaezt/pyxis/blob/master/CFTemplates/NetworkingLayer-Pyxis.yml)

The template export some properties that can be used by others CFTemplates, for instance

    VPCID
    SubnetsID
    AvailabilitiesZonesID
  

## Servers Layer

The servers layer includes the following components:

* Two Bastion Servers in two different AZ
* Web Instances
* ELB

This was achived by creating another CF Template [SeverStackPyxis](https://github.com/fpelaezt/pyxis/blob/master/CFTemplates/ServersLayer-Pyxis.yml)


## Replication steps
Follow the following steps to recreate the infrastructure in AWS

#####Pre-requisistes
* Create a KeyPair called DevOps01

#####Steps

* Connect to Region: us-west-2
* Initiate Networking Stack with name "SeverStackPyxis"
* Initiate Server Stack using the previous template "SeverStackPyxis"

## Evidences
Stacks created successfully
![](https://github.com/fpelaezt/pyxis/blob/master/Pictures/CFStacks.png)

VPC created successfully
![](https://github.com/fpelaezt/pyxis/blob/master/Pictures/VPC.png)

Connect to BastionPublic
![](https://github.com/fpelaezt/pyxis/blob/master/Pictures/BastionPublic.png)


## To-Do
The following list shows the next-steps or improvements in the automation process.
* Bastion Server in private subnet
* Automate orchestration using AWS SDK with Python
* Define Region
* Define AMI in Region
* Define KeyPair
* Create DB Instance
* Creatio
* Deploy application