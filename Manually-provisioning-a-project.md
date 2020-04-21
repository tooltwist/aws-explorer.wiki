
# What we'll be creating
By the time you come here, you hopefully understand what we mean when we say "environment". If not [[read here|Provisioning an Environment]].

In this section we create the ability for a ***project*** to run inside an environment's ECS Cluster, where it will be resistant to server failures, automatically scaling (if you set it up), and accessible to the Internet via a load balancer.


There are two distinct operations we set up with projects.

The first is to run inside an environment's ECS Cluster, where it will be resistant to server failures, automatically scaling (if you set it up), and accessible to the Internet via a load balancer. The same Docker image can be promoted from one environment to the next, and should run exactly the same each time.

The second operation is setting up a build pipeline to build those Docker images and place them in a Docker image repository. We do this using Amazon's CodePipeline and ECR (Elastic Container Repository). Note that we do not create a separate ECR repository for each environment. Instead we have a single ECR repository, from which each environment can pull the Docker image it requires.

In this section we set up the service, and in [[Provisioning a Build Pipeline]] we set up the build pipeline.

![docker-promoting-50](https://user-images.githubusercontent.com/848697/79914553-173bb980-8458-11ea-840e-55607a00b808.png)


# Before you start
Before you can begin, you need to have an environment, and you need to know it's name and the prefix used when it was created.

In addition you will need your project built into a Docker Image. If you don't have that already, have the development team look at [[Preparing a Project for Deployment]]. There will be a step below where they load their initial Docker image into the ECR repository. More about that later...

One last thing... do you know that [[aws-explorer|Provisioning using aws-explorer]] can make provisioning easier, right?

# Provisioning

There are three steps in provisioning a project, the second and third using Cloudformation templates.

Go though the following steps. For each you will need to go to your [Cloudformation](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#/stacks) stacks page. Select `Create stack -> with new resources (standard)`. Copy in the URL of the template below and press _Next_ then enter the fields as discussed below.

After filling in the fields as described below, skip through the remaining pages. No additional input is required unless specifically mentioned.


In values for environment `EEEEEE` and prefix `PPP` _must_ be the same as when the environment was created.


# Step One - Create an ECR Repository (first time only!)
As discussed above, Amazon ECR (Elastic Container Repository) is a repository for your Docker images.

There will be **one** ECR repository for each project, irrespective of how many environments you deploy it to. The name of the repository should be the name of the project's repository in Github with a hyphen to replace the slash. For example, for `tooltwist/acme` you would create an ECR repository named `tooltwist-acme`.

If you already have an ECR repository for the project, go to step 2 now.


### Template
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-04-01/21.project-ecr-image-repo.cf`

### Fields

|Field|Description|
|-----|-----------|
| Stack Name | ecr-repositoryname  (e.g. 'ecr-tooltwist-acme') |
| Docker image repository | Repository name (e.g. tooltwist-acme) |

Once the repository is created, go to your [ECR Dashboard](https://ap-southeast-1.console.aws.amazon.com/ecr/repositories?region=ap-southeast-1), select the new repository and press the _View push commands_ button.

Before proceeding to Step 2, have the development team use these instructions to push an initial Docker image for their application to the repository. Have them tag this image as ***initial*** (not latest, as in the instructions).

In the future we will use a build pipeline to create the Docker images for this project, but to get the first deployment working we need to 'seed' the ECR repository with an initial version. (It's a "chicken or egg came first" sort of problem).


# Step Two - Create the Load balancer

### Template
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-04-01/11.env-network.cf`

### Fields

|Field|Description|
|-----|-----------|
| Stack Name | EEEEEE-vpc  (e.g. 'dev-vpc') |
| Contact Email | Who to call if there is a problem |
| Cost Code | This can be used to identify resources for billing purposes |
| Environment Name | EEEEEE |
| Prefix | PPP- (e.g. 'v1-')|

### What this creates

1x Virtual Private Cloud (VPC)  
1x Internet Gateway  
2x Public subnets (One in each availability zone)  
2x Private subnets (One in each availability zone)  
2x NAT Gateways (One in each availability zone)  
2x Route tables (One public, one private)  
1x Load balancer security group  
1x Application security group  
1x Database security group  
1x Database Subnet  
1x Cache subnet (e.g. REDIS)  






# Step Two - Provision the Jump Boxes

### Template
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-04-01/12.env-jumpboxes.cf`

### Fields

|Field|Description|
|-----|-----------|
| Stack Name | EEEEEE-jumpboxes  (e.g. 'dev-jumpboxes') |
| Environment Name | EEEEEE |
| Instance Type | t2.nano (It's only a jumpbox) |
| Prefix | PPP- (e.g. 'v1-')|

### What this creates

2x EC2 instances for jump boxes, in the public subnets, in each of the availability zones.


# Step Three - Provision the ECS Cluster.
This step can be started before step2 finishes.

### Template
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-04-01/13.env-ecs-cluster.cf`

### Fields

|Field|Description|
|-----|-----------|
| Stack Name | EEEEEE-cluster  (e.g. 'dev-cluster') |
| Cluster size | How many EC2 instances do you want in the cluster? If unsure start with 1 |
| Environment Name | EEEEEE |
| Instance Type | Choose an EC2 size appropriate for the environment's purpose |
| Prefix | PPP- (e.g. 'v1-')|

On the final page, select _I acknowledge that AWS CloudFormation might create IAM resources_ and create the stack.

### What this creates

1x Role definition for the ECS services.  
1x ECS Cluster  
1x Autoscaling group  
1x Launch Configuration  


## What next?
Now you can [[Provision a Project|Provisioning a Project]] into your new environment.




