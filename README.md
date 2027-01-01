# AWS Custom VPC with Bastion

A custom AWS network with a public and a private subnet.

## Architecture

```mermaid
flowchart LR
    Me[My laptop] -->|SSH| Bastion[Public EC2 / bastion]
    Bastion -->|SSH| Private[Private EC2]
    Private -->|Outbound only| NAT[NAT Gateway]
    NAT --> IGW[Internet Gateway]
    IGW --> Internet
```

## What I built

| Part | Details |
|---|---|
| VPC | 10.0.0.0/16, eu-west-2 |
| Public subnet | 10.0.1.0/24, routes to the Internet Gateway |
| Private subnet | 10.0.2.0/24, routes to the NAT Gateway |
| Public security group | HTTP from my IP only |
| Bastion security group | SSH from my IP only |
| Private security group | SSH from the bastion security group only |
| Monitoring | CloudWatch detailed monitoring |

## Private route table
![Private route table](vpcscreenshots/screenshot5.png)

The traffic goes from the private subnet to the NAT gateway.

## EC2 instances
![EC2 instances](vpcscreenshots/8ec2.png)

The servers are in the same VPC the security group allows http from my ip and the public ec2 has a public ip that can be reached from the internet. The private ec2 instance doesn't have a public ip it could only be reached within the vpc.

## Testing
![Curl result](vpcscreenshots/9curl.png)

As shown above this was ran in the private server, the ip returned is matched to the nat gateways elastic ip, proving the traffic went through the NAT. 

## Bastion Host
![Curl result](vpcscreenshots/bastion-login.png)
![Curl result](vpcscreenshots/bastion-privatesg.png)
Previously i used the public ec2 instance to reach the private instance. I decided to move ssh to a bastion, the private server only allows ssh from the bastions security group.
10.0.1.187 is the bastions private IP, this shows I connected through it.

## Cloudwatch - Monitoring

![cloudwatch](vpcscreenshots/privateec2-cloudwatch.png)

Monitoring ec2 instances.

## Key takeaways

- Built a custom vpc network with a public and private subnet.
- Configured routing for internet access, using an Internet Gateway for the public subnet and a NAT Gateway for the private one.
- Deployed bastion host to access private ec2.
- Enabled cloudwatch to monitor the ec2 instances - cpu utilisation and traffic flow in and out across the network.
- When test the ssh connection it got to bastion but hung on the private server, this was due to the private instance being stopped.


