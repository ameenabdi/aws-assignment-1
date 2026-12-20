# AWS VPC – Assignment 1

A custom VPC built in the AWS console, with public and private subnets, a NAT Gateway, a bastion host and CloudWatch monitoring.

## What I built
- **VPC:** `10.0.0.0/16`
- **Public subnet:** `10.0.0.0/24`, routes to the Internet Gateway
- **Private subnet:** `10.0.1.0/24`, routes to the NAT Gateway (outbound only)
- **EC2s:** a public instance, a private instance (no public IP) and a bastion host
- **Security groups:** the private instance only accepts SSH and ping from the bastion's security group

![VPC](VPC%201.png)

## Network
### Subnets
![Subnets](2%20SUBNETS%20.png)

### Internet Gateway
![IGW](IGW.png)

### NAT Gateway
![NAT Gateway](NAT%20GW.png)

### Public route table
![Public routes](PUBLIC%20RT%20%28ROUTES%29.png)
![Public association](PUBLIC%20RT%20%28SUBNET%20ASSOCIATION%29.png)

### Private route table
![Private routes](PRIV%20RT%20%28ROUTES%29.png)
![Private association](PRIV%20RT%20%28SUBNET%20ASSOCIATION%29.png)

## EC2 and security groups
![EC2 instances](EC2%20INSTANCES.png)
![Public SG](PUBLIC%20SG%20%28INBOUND%20RULES%29.png)
![Private SG](PRIVATE%20SG%20%28INBOUND%20RULES%29.png)
![Bastion SG](BASTION%20SG%20%28INBOUND%20RULES%29.png)

## Testing
### Public → private ping ✅
![Ping private](PING%20THE%20PRIVATE%20SUBNET%20.png)

### Public → internet ping ✅
![Internet ping](PUBLIC_EC2_INTERNET_PING.png)

## Bonus
### Bastion host
SSH from my laptop into the bastion, then ping to the private instance with 0% packet loss.

![Bastion ping](BASTION%20PING%20TO%20PRIV%20SUBNET.png)

### CloudWatch
Detailed monitoring enabled on all 3 instances.

![CloudWatch public](CLOUDWATCH%20%28PUBLIC%20SUBNET%29.png)
![CloudWatch private](CLOUDWATCH%20%28PRIV%20SUBNET%29.png)
![CloudWatch bastion](CLOUDWATCH%20%28BASTION%20SERVER%29.png)

## What I learned
- The NAT Gateway sits in the **public** subnet but serves the **private** one.
- Security group rules can use another **security group** as the source, not just an IP.
- EC2 Instance Connect comes from AWS's IPs, so a "My IP" rule blocks it.

## Cleanup
I deleted the NAT Gateway, released the Elastic IP and terminated the instances to avoid charges.
