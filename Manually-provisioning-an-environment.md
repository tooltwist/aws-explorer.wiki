# A word of warning
Are you sure you need a new environment? At Tooltwist we rarely set up up new environments. We certainly do not set up a new environment for each project. If you are setting up a new project, do you have existing environments where you can deploy it?

Ideally you will have an environment for your various phases - Continuous Build (CI/CD), ... UAT... through to staging and production. You can then run multiple projects in each of these environments.


# Before you start
Before you can begin, you will need to choose a name for your environment (not too long!) and also take note of the ***prefix*** you will use. For a quick discussion on prefixes see the [[Prerequisites]] page.

# Provisioning

There are three stages of provisioning an environment, each utilising it's own Cloudformation template. These three steps could be combined into a single Cloudformation template, but are kept separate to make it easy to customise a particular aspect of the set up. Feel free to download and modify these templates to create your own customisation. Typical tweaks involve adjustments to use Fargate and Kubernetes.

Go though the following steps. For each you will need to go to your [Cloudformation](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#/stacks) stacks page. Select `Create stack -> with new resources (standard)`. Copy in the URL of the template below and press _Next_ then enter the fields as discussed below.

After filling in the fields as described below, skip through the remaining pages, where no input is required unless specifically mentioned.

## Step One - Provision the Network

### Template
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-04-01/11.env-network.cf`

### Fields

`EEEEEE` is the environment name and `PPP` is the prefix described above.

|Field|Description|
|-----|-----------|
| Stack Name | EEEEEE-vpx  (e.g. 'dev-vpx') |
| Contact Email | Who to call if there is a problem |
| Cost Code | This can be used to identify resources for billing purposes |
| Environment Name | EEEEEE |
| Prefix | PPP- (e.g. 'v1-')|

### What this creates

1x Virtual Private Cloud (VPC)  
1x Internet Gateway  
2x Public subnets <sup>\*</sup>  
2x Private subnets <sup>\*</sup>  
2x NAT Gateways <sup>\*</sup>  
2x Route tables  
1x Load balancer security group  
1x Application security group  
1x Database security group  
1x Database Subnet  
1x Cache subnet (e.g. REDIS)  


\* = One in each availability zone

## Step Two - Provision the Jump Boxes


## Step Three - Provision the ECS Cluster.







