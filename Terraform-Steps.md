Create VPC
name = myvpc
IPv4 CIDR = 10.0.0.0/16
No IPv6

Enable DNS Hostnames

Create Internet Gateway (IGW)
name = accesstointernet
attach o VPC

Create Public Subnet A/B > attach to VPC
-10.0.1.0/24
-10.0.2.0/24
separate availability zones
auto-assign IPv4

Create Private Subnet A/B > attach VPC
-10.0.3.0/24
-10.0.4.0/24
separate availability zones
DO NOT auto-assign IPv4


Create Route Tables
name=PublicRouteTable
Associate with Public Subnet A/B
Destination 10.0.0.0/16 | Target local
Destination 0.0.0.0/0 | Target igw-XXXXXXXX

name=PrivateRouteTable
Associate with Private Subnet A/B
DOES NOT route to IGW
-Destination 10.0.0.0/16 | Target local 

Create EC2 Instance
Ubuntu, East-1, t2.micro,
Key pair (login) = vockey
Attach to VPC
Auto-assign public IP
Create Security Group: name=
Addsecurity group rule 
--1) keep SSH rule
--2)Type=http | source=anywhere
--3)Type=MYSQL/Aurora | Source=10.0.0.0/16
IAM / Secrets Manager (???)
Add code to be ran after image creation to create application (maybe reference GitHub?)

Create Realtional Database (Amazon RDS)
Create security group + open ports to connect to EC2 server
