# Deploy a High-Availability Web App with CloudFormation

Infrastructure as code that deploys a highly available web application (Udagram) on AWS using CloudFormation.

![Architecture diagram](./diagram.png)

## What it creates
- Network stack: VPC, public and private subnets across availability zones, internet and NAT gateways, route tables (`Network.yml`)
- Application stack for the web servers (see `udagram-stack.png`)

## Files
| File | Purpose |
|---|---|
| `Network.yml` | CloudFormation template for the network |
| `network-parameters.json` | Parameters for the network stack |
| `create.sh` | Creates a stack |
| `update.sh` | Updates a stack |
| `diagram.png` | Architecture diagram |

## Usage
Requires the AWS CLI configured with your credentials.
```bash
./create.sh <stack-name> Network.yml network-parameters.json
./update.sh <stack-name> Network.yml network-parameters.json
```

## Built with
AWS CloudFormation · AWS CLI · Shell
