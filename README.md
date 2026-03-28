# AWS VPC Private Subnet with NAT Gateway

## AWS Services Used
- Amazon VPC
- Subnets (Public + Private)
- Internet Gateway (IGW)
- NAT Gateway with Elastic IP
- EC2 instances

## Architecture Diagram
![Week 4 Architecture Diagram](https://github.com/user-attachments/assets/4de7e232-c60c-4856-8be7-1c718dbee1ca)


## Deployment Steps

1. Created VPC: `week4-vpc` (CIDR 10.0.0.0/16)
2. Created Public Subnet: `10.0.1.0/24` (auto-assign public IP)
3. Created Private Subnet: `10.0.2.0/24` (no public IP)
4. Created Internet Gateway and attached to VPC
5. Created Public Route Table:
   - Route: `0.0.0.0/0 → IGW`
   - Associated with my public subnet
6. Created NAT Gateway in public subnet with Elastic IP
7. Created Private Route Table:
   - Route: `0.0.0.0/0 → NAT Gateway`
   - Associated it with my private subnet
8. Launched EC2 instance in private subnet (no public IP)
9. Verified outbound connectivity via NAT Gateway (command: `sudo dnf update -y`)

## Screenshots

### VPC Overview
![VPC Overview](https://github.com/user-attachments/assets/48094d72-95bf-4dcd-864c-8bfaae42b6ce)

### Subnet (Private & Public)
![Subnets](https://github.com/user-attachments/assets/913c4485-a678-47d5-9da5-10552300bfce)

### NAT Gateway
![NAT Gateway](https://github.com/user-attachments/assets/5fda6241-9d62-48ed-9ff3-da2bae04a080)

### Public Route Table
![Public RT](https://github.com/user-attachments/assets/6741778e-8e9d-4569-b8cf-557d3704a9e8)

### Private Route Table
![Private RT](https://github.com/user-attachments/assets/15c22335-700d-49fa-86d0-6ecdb9ad036a)

### EC2 Instance (Private)
![EC2 instance](https://github.com/user-attachments/assets/1ade2b35-7ff8-485d-89df-79ee11817406)

### Outbound Internet Test
![Terminal showing successful update](https://github.com/user-attachments/assets/6704de23-095d-4894-90d7-3ec38af8be6c)

## Lessons Learned

1.	Subnet behavior (public vs private): Subnet accessibility is determined by its route table. Public subnets route 0.0.0.0/0 through an Internet Gateway (IGW) and require public IPs for inbound traffic. Private subnets do not have direct internet access.
2.	NAT Gateway vs Internet Gateway: A NAT Gateway masks private IPs, exposing only its assigned public IP to the IGW. An IGW provides a path for instances with public IPs to access the internet directly.
3.	Statefulness of NAT Gateway: When private instances send outbound traffic via NAT, the NAT tracks session state to route inbound responses back correctly.
4.	Public IP addresses: Only needed for instances that must receive inbound traffic from the internet
  
## Notes

This project is for **learning and portfolio purposes**. In production, additional considerations would be added.
