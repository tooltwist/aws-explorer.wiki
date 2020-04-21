We do not provide templates to create databases, firstly because it should not need to be done often, but also because there are way too many options. It's much simpler if you create the database(s) for your environment using the [Amazon RDS Console](https://ap-southeast-1.console.aws.amazon.com/rds/home?region=ap-southeast-1).

Set up the database how you wish, but place it in the database security group that was defined by the environment provisioning scripts. This will ensure that the projects you deploy on the environment have access to the database.

DO NOT GIVE THE DATABASE ACCESS FROM THE INTERNET.

If you wish to load data or otherwise access the database, we recommend using the `aws-explorer` commands described at [[Accessing the remote environment]]. Our CloudFormation templates set up multiple hurdles and layers to prevent unauthorised access, so multiple hops and authentication steps are required to get through the jump boxes. A complex double-ssh-tunneling command can make access simpler (but not less secure) however the required commands are way too confusing! Using [aws-explorer](https://www.npmjs.com/package/aws-explorer) makes it relatively easy.

