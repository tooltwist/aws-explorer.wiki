This wiki page won't attempt to replace the [AWS documentation](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started.html), but will offer a few tips...


## SSM on the server

Moving parts:

1. To start a Session Manager SSH session, version 2.3.672.0 or later of SSM Agent must be installed on the managed instance.

2. The user needs permissions.

3. Initially we can run a shell on an instance using SSM.

4. We can then start SSH over SSM.

5. SSH will require .pem files, etc.


## Quick Diagnosing Problems

- On the server:
      `yum info amazon-ssm-agent` (It should say _Installed Packages_, not _Available Packages_)
      ps -ef | grep amazon-ssm-agent  
      sudo systemctl enable amazon-ssm-agent  
      sudo systemctl start amazon-ssm-agent  
      sudo systemctl status amazon-ssm-agent  

- From the EC2 Instances screen, press _Connect_ at the top, then session manager. It provides useful error messages.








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
https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html#sessions-start-ssh


# Debugging
Set this up one step at a time.

1. Get the access from the console working. 
2. Get the straight SSM session login working. You can use aws-explorer to do this.
3. Get SSH over SSM working.

There have been problems getting SSH over SSM to accept connections - it seems the `aws ec2-instance-connect send-ssh-public-key ...` command is not working with our standard setup for some servers. If this happens, login with the SSM session (2) then `sudo su - ec2-user` and install you .pub credentials file in the .ssh directory with the correct permissions.


# SSM Agent Version

You need version 2.3.672.0 or higher of SSM Agent for SSH-over-SSM to work.

- Recently created EC2 instances will have SSM Agent installed. For older EC2 instances you can [install SSM Agent manually](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-manual-agent-install.html).

- Determine the current agent version use the managed instance [dashboard](https://ap-southeast-1.console.aws.amazon.com/systems-manager/managed-instances?ap-southeast-1&region=ap-southeast-1), or run `yum info amazon-ssm-agent` within the EC2 instance.

- To update the SSM Agent manually, see [here](https://docs.aws.amazon.com/systems-manager/latest/userguide/rc-console.html#rc-console-agentexample). Alternatively, you can use the CLI (replace the instance IDs, region, etc)...

      aws ssm send-command --document-name "AWS-UpdateSSMAgent" --document-version "1" --targets '[{"Key":"InstanceIds","Values":["i-01f228cf79ad1edf9"]}]' --parameters '{"version":[""],"allowDowngrade":["false"]}' --timeout-seconds 600 --max-concurrency "50" --max-errors "0" --region ap-southeast-1

- Once you have this working, it is best to enable [automatic update every two weeks](https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-agent-automatic-updates.html).


# References

https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html#sessions-start-ssh  

https://nullsweep.com/a-better-way-to-ssh-in-aws/  

[Sending the SSH Key to the EC2 instance](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2-instance-connect/send-ssh-public-key.html)  

