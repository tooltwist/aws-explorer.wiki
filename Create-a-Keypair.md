Before you create an environment in AWS, you will need a **keypair**.

The keypair allows you to log into the AWS server instances you create. The following steps must be completed using the AWS Dashboard. You'll create the keypair, then download and install it on your machine. Don't lose this file, or you will not be able to login to the environment you create.

Before you start you will need two things:

1. Choose the name of the environment you will create. Keep it short.

2. Choose a short prefix that will be used at the start of the names of AWS resources, as they are created. This will allow you to identify the resources you've created. Keep the prefix short (e.g. 'abc_'), you can use the same prefix for multiple environments. The prefix should start with a lower case letter.

Replace the `ppp` with your prefix (e.g. j-) and `eeeee` below with your environment name. The example below is for Singapore (ap-southeast-1) but feel free to change this to another AWS region (e.g. ap-southeast-2 for Sydney).

```
  Each environment requires a master Key Pair, used to access the servers.
  1. Go to the following URL:
      https://ap-southeast-1.console.aws.amazon.com/ec2/v2/home?region=ap-southeast-1#KeyPairs:sort=keyName
  2. Create a key pair named:
      ppp-eeeee-ap-southeast-1
  3. The keypair should be automatically downloaded to you machine, where you can install it:
      $ mv ~/Downloads/ppp-eeeee-ap-southeast-1.pem ~/.ssh
      $ chmod 600 ~/.ssh/ppp-eeeee-ap-southeast-1.pem
  4. On a Mac, also run:
      $ xattr -d com.apple.metadata:kMDItemWhereFroms ~/.ssh/ppp-eeeee-ap-southeast-1.pem
      $ xattr -d com.apple.quarantine ~/.ssh/ppp-eeeee-ap-southeast-1.pem
```