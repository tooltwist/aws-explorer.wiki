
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

One last thing... you do know that [[aws-explorer|Provisioning using aws-explorer]] can make provisioning easier, right?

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
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-05-05/21.project-ecr-image-repo.cf`  
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-09-02/21.project-ecr-image-repo.cf`  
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
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-04-01/31.app-loadbalancer.cf`  
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-05-05/31.app-loadbalancer.cf`  
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-09-02/31.app-loadbalancer.cf`  
### Fields

|Field|Description|
|-----|-----------|
| Stack Name | EEEEEE-AAAAA-loadbalancer  (e.g. 'dev-acme-loadbalancer') |
| Application Name | AAAAA (e.g. acme) |
| Cost Code | This can be used to identify resources for billing purposes |
| Environment Name | EEEEEE|
| Healthcheck path | (e.g. /api/healthcheck) |
| Prefix | PPP- (e.g. 'v1-')|

### What this creates

1x Cloudwatch log group  
1x Secrets Manager secret  
1x Application Load Balancer (ALB)  
1x Load Balancer Listener  
1x Listener Rule  
1x Target Group  






# Step Three - Provision the ECS Service

### Template
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-04-01/32.app-ecs-service.cf`  
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-05-05/32.app-ecs-service.cf`  
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-09-02/32.app-ecs-service.cf`  

### Fields

|Field|Description|
|-----|-----------|
| Stack Name | EEEEEE-AAAAAA-service  (e.g. 'dev-acme-service') |
| Prefix | PPP- (e.g. 'v1-')|
| Environment Name | EEEEEE |
| Application Name | AAAAAA (e.g. acme) |
| DockerImageRepository | our ECR repo (e.g. tooltwist-acme) |
| Version | Our initial seed version ('initial') |
| Desired count | start with 1 |
| Memory | 256 for NodeJS, more for Java |
| Port | Ask the development team (usually 3000 or 4000) |

Select _I acknowledge that AWS CloudFormation might create IAM resources._ on the final page and press _Create Stack_.

### What this creates

1x ECS Service Role  
1x ECS Service  
1x ECS Task Definition  



## What next?
Your project will now be trying to start, but without a configuration it is probably failing it's healthchecks and continually restarting. You will need to [[give the project a configuration|Give a project a configuration]].



