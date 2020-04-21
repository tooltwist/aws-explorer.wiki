Before you create an environment in AWS, you will need a **keypair**.

The keypair allows you to log into the AWS server instances you create. The following steps must be completed using the AWS Dashboard. You'll create the keypair, then download and install it on your machine. Don't lose this file, or you will not be able to login to the environment you create.

Replace the xxxx below with the name of the environment you will be creating.

```
  Each environment requires a master Key Pair, used to access the servers.
  1. Go to the following URL:
      https://ap-southeast-1.console.aws.amazon.com/ec2/v2/home?region=ap-southeast-1#KeyPairs:sort=keyName
  2. Create a key pair named:
      nbt-brat-ap-southeast-1
  3. The keypair should be automatically downloaded to you machine, where you can install it:
      $ mv ~/Downloads/nbt-brat-ap-southeast-1.pem ~/.ssh
      $ chmod 600 ~/.ssh/nbt-brat-ap-southeast-1.pem
  4. On a Mac, also run:
      $ xattr -d com.apple.metadata:kMDItemWhereFroms ~/.ssh/nbt-brat-ap-southeast-1.pem
      $ xattr -d com.apple.quarantine ~/.ssh/nbt-brat-ap-southeast-1.pem
```