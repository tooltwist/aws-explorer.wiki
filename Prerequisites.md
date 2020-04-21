1. Have the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html) installed on your machine.
2. Have `~/.aws/credentials` set up to allow access to your AWS account.
3. Be logged in to your [AWS Management Console](https://ap-southeast-1.console.aws.amazon.com/console/home).
4. Set an environment variable to access to AWS account you will be using:

```
export AWS_PROFILE=twisttest_phil
```

5. In a busy AWS account it can sometimes be difficult to know which person, or which tool, created each of the myriad resources. To simplify identification, our scripts will prefix the name of each resource whenever possible. We update our Cloudformation scripts occasionally - these prefixes can also help you determine which environments and project you would like to upgrade.

```
export AEPREFIX=20
```

For the manual provisioning steps, we will indicate where this prefix should be used with `PPP`.
