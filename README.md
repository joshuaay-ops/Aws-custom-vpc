# AWS Custom VPC with Bastion Host and NAT Gateway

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
| Public security group | SSH and HTTP from my IP only |
| Private security group | SSH from the public security group only |

## Private route table
![Private route table](screenshots/05-private-routes.png)

WRITE HERE: why does private traffic go to the NAT?

## EC2 instances
![EC2 instances](screenshots/08-ec2-instances.png)

WRITE HERE: why does only one have a public IP?

## Testing
![Curl result](screenshots/09-curl-result.png)

WRITE HERE: what does this IP prove?

## What I learned

WRITE HERE: 2 or 3 things, including one that confused you

## What I'd improve

- Build it with Terraform
- Use more than one Availability Zone
- Replace the bastion with SSM Session Manager
