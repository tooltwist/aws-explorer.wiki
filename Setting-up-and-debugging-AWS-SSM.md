This wiki page won't attempt to replace the [AWS documentation](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started.html), but will offer a few tips...


## SSM on the server

### Connect through the console

### The SSM Agent
We usually use Amazon Optimized Images in our deployments, which already have **amazon-ssm-agent** installed.

[Practice installing or updating SSM Agent on an instance](https://docs.aws.amazon.com/systems-manager/latest/userguide/getting-started-agent.html)

[Manually install SSM Agent on EC2 instances for Linux](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-manual-agent-install.html#agent-install-al2)

## Permissions for Instance
- Agent inside instance
- Instance must have AmazonSSMManagedInstanceCore

Testing
1. test from [console](https://ap-southeast-1.console.aws.amazon.com/systems-manager/home?region=ap-southeast-1) first
[Start a session](https://ap-southeast-1.console.aws.amazon.com/systems-manager/session-manager/start-session?region=ap-southeast-1)


ZZZZZZZZ
[Attaching an IAM role to an instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html#attach-iam-role)

Updating agent
[Useful guide and explanation](https://www.cmdsolutions.com.au/managing-your-instance-sessions/)
sudo yum update amazon-ssm-agent




## Permissions for User
ssm:StartSession

documents:
SSM-SessionManagerRunShell
AWS-StartSSHSession


## Installation on user machine
- AWS CLI
- plugin
- ~/.aws/credentials
- Maybe .pem files?


# Types of Access
- Legacy via Jumpbox (double SSH tunnel)
- Via SSM
- Via SSH over SSM
1.1 Specific
1.1 Automatic, with proxy command


Installing and configuring SSM Agent on EC2 instances for Linux
https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-install-ssm-agent.html
