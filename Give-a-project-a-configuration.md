## Accessing the Configuration
In the step where you deployed a project to an environment, an AWS Secrets Manager secret would have been created. You should be able to see that on your [Secrets Manager console](https://ap-southeast-1.console.aws.amazon.com/secretsmanager/home?region=ap-southeast-1#/listSecrets).

The project will have the JUICE_CONFIG environment variable referencing this Secret, and if the developers have completed the [[Preparing a Project for Deployment]] steps, the project should be able to access that secret.

In some cases the service and also its startup may have a permissions problem accessing the secret. In this case the log file will indicate the ***assumed role***, and the ***action*** and ***resource*** the role needs to grant. If you go into your [IAM Role Console page](https://console.aws.amazon.com/iam/home?#/roles) and search for the environment name you will see the roles for the service, including the roles that need to be updated.

You can add this with an inline policy. For example, role `j-xyz-ECSRole` adding this inline policy:

    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Action": "secretsmanager:GetSecretValue",
                "Resource": "arn:aws:secretsmanager:ap-southeast-1:278087993445:secret:j-tt21j1-loginservice-XSgLlj",
                "Effect": "Allow"
            },
            {
                "Sid": "VisualEditor0",
                "Effect": "Allow",
                "Action": "ssm:GetParameters",
                "Resource": "arn:aws:ssm:ap-southeast-1:278087993445:parameter/j-tt21j1-loginservice"
            }
        ]
    }

The ECSRole for the environment might need the ability to access secrets (e.g. j-xyz-ECSRole):

    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "VisualEditor0",
                "Effect": "Allow",
                "Action": "secretsmanager:GetSecretValue",
                "Resource": "*"
            }
        ]
    }

For security reasons we do not enable this access in our Cloudformation scripts. We need you to explicitly enable access to Secrets Manager secrets.

## Updating the configuration
If you view, and then edit the Secrets Manager secret, the json you place there will become available to the application. We recommend you access this config information using our [Juice configuration client](@tooltwist/juice-client), as suggested in the steps for preparing a project. 

### Accessing a Database
If your project requires a database (most do) you can follow the steps at [[Provisioning a Database]] to set it up. If it is placed in the database security group created when the environment was provisioned it will be accessible if you put it's endpoint url in your application configuration.

