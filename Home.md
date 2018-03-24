<<<<<<< HEAD
# InfraAsCode Pyxis Exercise
=======
# Infrasture as a Code: Pyxis exercise
>>>>>>> 12fe5cc306d6ae828b9646beb010ec8cd0f691e9

This project creates the following infrastructure using automation technologies.

![](https://github.com/fpelaezt/pyxis/blob/master/Pictures/InfrastructureDiagram.png)

##  Networking Layer

The networking layer includes the following components:
* VPC
* Availability Zones
* IGW
* NAT Gateway
* Elastic Load Balancer

This was achived by creating a CloudFormation template. The template file can be located in the following link: [NetworkStackPyxis](https://github.com/fpelaezt/pyxis/blob/master/CFTemplates/NetworkingLayer-Pyxis.yml)

The template export some properties that can be used by others CFTemplates, for instance

    VPCID
    SubnetsID
    AvailabilitiesZonesID
  

## Servers Layer

The servers layer includes the following components:

* Bastion Server in one of the public subnets

This was achived by creating another CF Template [SeverStackPyxis](https://github.com/fpelaezt/pyxis/blob/master/CFTemplates/ServersLayer-Pyxis.yml)


## Reproduction steps
* Connect to Region: us-west-2
* Initiate Networking Stack with name "SeverStackPyxis"
* Initiate Server Stack using the previous template "SeverStackPyxis"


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