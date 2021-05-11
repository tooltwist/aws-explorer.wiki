# A word of warning
Are you sure you need a new environment? At Tooltwist we rarely set up up new environments. We certainly do not set up a new environment for each project. If you are setting up a new project, do you have existing environments where you can deploy it?

Ideally you will have an environment for your various phases - Continuous Build (CI/CD), ... UAT... through to staging and production. You can then run multiple projects in each of these environments.

# What we'll be Creating
An environment is an Amazon ECS Cluster running inside a Virtual Private Cloud, compartmentalised into separate sub nets and security groups across multiple availability zones. The ECS Hosts and the services they run are not exposed to the public Internet, and can only be accessed via one of jump boxes this environment sets up. For extra security, the jump boxes should be shut down when not in use.

The environment does not provide a database by default, but it does provision the subnets and a security group for any databases (e.g.g Aurora) or caches (e.g. REDIS) you will later add to the environment. In a non-production environment you will typically add one database instance, with internal databases assigned for each project you deploy in the environment.

--- diagram goes here ---


# Before you start
Before you can begin, you will need to choose a name for your environment (not too long!) and also take note of the ***prefix*** you will use. For a quick discussion on prefixes see the [[Prerequisites]] page.

One last word... do you know that [[aws-explorer|Provisioning using aws-explorer]] can make provisioning easier?

# Provisioning

There are three stages of provisioning an environment, each utilising it's own Cloudformation template. These three steps could be combined into a single Cloudformation template, but are kept separate to make it easy to customise a particular aspect of the set up. Feel free to download and modify these templates to create your own customisation. Typical tweaks involve adjustments to use Fargate and Kubernetes.

Go though the following steps. For each you will need to go to your [Cloudformation](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#/stacks) stacks page. Select `Create stack -> with new resources (standard)`. Copy in the URL of the template below and press _Next_ then enter the fields as discussed below.

After filling in the fields as described below, skip through the remaining pages, where no input is required unless specifically mentioned.


In the descriptions below the environment `EEEEEE` and prefix `PPP` _must_ be the same in every step.


# Step One - Provision the Network

### Template
(templates at https://s3.console.aws.amazon.com/s3/buckets/tooltwist.aws-explorer.templates.2020-10-11)  

`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-04-01/11.env-network.cf`  
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-09-02/11.env-network.cf`  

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
Bastion Boxes (Jumpboxes) are now optional, since AWS started allowing access to instances via SSM (see [here](https://www.youtube.com/watch?v=dhPtThh-ShI) and [here](https://www.youtube.com/watch?v=-ASMtZBrx-k) for an overview).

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

Note: this step creates AWS instances and requires a keypair for the prefix and environment name to access those instances. If you don't have a keypair already, take a few minutes to [[Create a Keypair]].

### Template
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-09-02/13.env-ecs-cluster.cf`  
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-09-02/12.env-ecs-cluster.cf`  
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2021-10-11/12.env-ecs-cluster.cf`  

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




