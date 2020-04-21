The first step is to make sure you have AWS CLI installed on your machine, and make sure you have your access credentials defined in `~/.aws/credentials`. Set an environment variable to access to AWS account you will be using:

```
export AWS_PROFILE=twisttest_phil
```

Running the `aws-explorer` command will guide you through the provisioning process.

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

You will then be guided through the steps to [[Create a Keypair]].


