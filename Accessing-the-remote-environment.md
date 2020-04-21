If you've used the Cloudformation stacks to provision your environments and services (and sometimes even if not), the following command will interrogate your AWS account and work out a command to get access.

```bash
aws-explorer -r ap-southeast-1 remote
```

Note that this does not find a 'hack' into your systems. It will require you to have the correct credentials in ~/.aws/credentials, and the necessary key pairs in your ~/.ssh directory.

### How does it work?

If you've used our standard provisioning templates, the only way to get to your database is from the ECS hosts. The only way to get to the ECS hosts is from one of the jump boxes, and the only way to get to the jump boxes is using SSH and having the required key pair.

We intentionally do not store the .pem file on the jump boxes, so even if someone does get access to them, they cannot proceed further.

It's a hell of a lot of trouble to go from your desktop machine, logging in multiple times, so you can connect to the database. Even then, you cannot access the database using a database tool on your local machine. Truth be known, all this security makes it almost impossible to set up your database.

To get around this hassle, we use a feature of the SSH protocol called [tunneling](https://en.wikipedia.org/wiki/Tunneling_protocol). By using multiple IP tunnels we can run an ssh command on our local machine and jump right through to one of the ECS host machines. We can similarly run a command on our local machine that invisibly passes through the jumpbox, the ECS host, and into the Mysql CLI on the remote database.

These commands are too complicated to work out each time, but with `aws-explorer` you just need to cut and paste them. Set your AWS_PROFILE environment variable and run the command above, then follow the prompts.