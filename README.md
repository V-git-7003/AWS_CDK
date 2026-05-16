# AWS CDK Beginner Notes

## What is AWS CDK?

AWS CDK (Cloud Development Kit) lets you define AWS infrastructure using programming languages like:

- Python
- TypeScript
- Java
- C#
- Go

Instead of writing large CloudFormation YAML files manually.

CDK internally generates CloudFormation templates and deploys them to AWS.

---

## CDK Architecture

```text
CDK Code
   ↓
CloudFormation Template
   ↓
AWS Resources
```

## Comparison of CloudFormation, CDK and Beanstalk

| Feature              | CloudFormation | CDK                      | Elastic Beanstalk              |
| -------------------- | -------------- | ------------------------ | ------------------------------ |
| Level                | Low-level IaC  | Higher-level IaC         | Managed app platform           |
| Uses code?           | YAML/JSON      | Yes                      | Minimal                        |
| Controls infra?      | Full           | Full                     | Partial                        |
| AWS manages servers? | No             | No                       | Yes                            |
| Good for             | Infra teams    | Developers               | Quick deployments              |
| Flexibility          | Very high      | Very high                | Medium                         |
| Learning curve       | High           | Medium                   | Low                            |
| Generates infra?     | Directly       | Generates CloudFormation | Automatically provisions infra |

## How to use CDK?

Install CDK
```bash
sudo npm install -g aws-cdk
```

Verify installation:
```bash
cdk --version
```

Create CDK Project
```bash
mkdir cdk
cd cdk

cdk init app --language python
```

Activate Virtual Environment
```bash
source .venv/bin/activate
```

Install Python Dependencies
```bash
pip install aws-cdk-lib constructs
```

Bootstrap AWS Environment

 &nbsp;  &nbsp; Creates:\
    &nbsp;&nbsp; &nbsp;&nbsp; CDKToolkit stack\
    &nbsp;&nbsp; &nbsp;&nbsp; bootstrap S3 bucket\
    &nbsp;&nbsp; &nbsp;&nbsp; deployment roles
    &nbsp;&nbsp; &nbsp;&nbsp; AWS Lambda

```bash
cdk bootstrap
```

Generate CloudFormation
```bash
cdk synth
```
Converts CDK code into CloudFormation template.

Deploy Stack
```bash
cdk deploy
```

Show Differences Before Deploy
```bash
cdk diff
```

Destroy Resources
```bash
cdk destroy
```
Deletes the stack and associated resources.


## Important Mental Model
```text
CDK
  ↓
Generates CloudFormation
  ↓
CloudFormation Creates AWS Resources
  ↓
CloudFormation is still the actual deployment engine underneath CDK.
```

## Useful AWS Commands

List stacks:
```bash
aws cloudformation list-stacks
```

Describe stacks:
```bash
aws cloudformation describe-stacks
```

Check region:
```bash
aws configure get region
```

## Notes
Browser AWS Console region does NOT control CDK deployment region.\
CLI profile region controls deployment target.\
CDK bootstrap resources are normal and expected.\
CDK is essentially a developer-friendly layer over CloudFormation.

