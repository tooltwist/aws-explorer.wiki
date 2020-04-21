### A word of Warning
Are you sure you need a new environment? At Tooltwist we rarely set up up new environments. We certainly do not set up a new environment for each project. If you are setting up a new project, do you have existing environments where you can deploy it?

Ideally you will have an environment for your various phases - Continuous Build (CI/CD), ... UAT... through to staging and production. You can then run multiple projects in each of these environments.


### Before you start
1. Have the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html) installed on your machine.
2. Have `~/.aws/credentials` set up to allow access to your AWS account.
3. Be logged in to your [AWS Management Console](https://ap-southeast-1.console.aws.amazon.com/console/home).
4. Set an environment variable to access to AWS account you will be using:

```
export AWS_PROFILE=twisttest_phil
```


### Provisioning the Environment

Running the `aws-explorer` command will guide you through the steps.

```
$ aws-explorer provision -r ap-southeast-1

     **********************************************************
     ***                                                    ***
     ***   NOTE: Region is ap-southeast-1 (Singapore)       ***
     ***                                                    ***
     **********************************************************

? What do you wish to create? (Use arrow keys)
❯ Environment 
  Application 
  Database 
  Cache 
```

Select _Environment_ and enter a name for your environment.

You will then be guided through the steps to

- [[Create a Keypair]]
- Use Cloudformation to set up the networks resources and security groups.
- Use Cloudformation to create the jump boxes.
- Use Cloudformation to provision the ECS cluster.

Once these steps are complete, your environment is ready for you to [[Provision a Project|Provisioning a Project]].


