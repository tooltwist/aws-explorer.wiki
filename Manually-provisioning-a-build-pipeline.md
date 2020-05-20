
# Prerequisites

By the time you come here, you should have [[provisioned an environment|Provisioning an Environment]] and [[provisioned a project|Provisioning a Project]] to run in that environment. You will also have created an ECR repository for storing the project's Docker images.

Before you can begin, you will need your project to contain a Dockerfile that builds a valid Docker Image. If you don't have that already, have the development team look at [[Preparing a Project for Deployment]]. It will be needed before you start here...




# What we'll be creating

In this section we create a build pipeline that will:  
- be triggered by changes to your source repository  
- will build a Docker image using your Dockerfile instructions  
- save the Docker image in the project's ECR repository  
- (optional) Notify Juice that a new version is available (not yet)  
- (optional) Deploy the Docker image in the provisioned environment / project.  

![docker-promoting-50](https://user-images.githubusercontent.com/848697/79914553-173bb980-8458-11ea-840e-55607a00b808.png)



# Provisioning

This is a simple process using a Cloudformation template. Go to your [Cloudformation](https://ap-southeast-1.console.aws.amazon.com/cloudformation/home?region=ap-southeast-1#/stacks) stacks page. Select `Create stack -> with new resources (standard)`. Copy in the URL of the template below and press _Next_ then enter the fields as discussed below.

The values for environment `EEEEEE`, prefix `PPP`, and application `AAAAAA` _must_ be the same as when the environment and project were created. After filling in the fields as described below, skip through the remaining pages. No additional input is required unless specifically mentioned.




### Template
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-04-01/33.app-codepipeline.cf`  
`https://s3-ap-southeast-1.amazonaws.com/tooltwist.aws-explorer.templates.2020-05-05/41.app-codepipeline.cf`  

### Fields

|Field|Description|
|-----|-----------|
| Stack Name | EEEEE-AAAAAA-codepipeline  (e.g. 'dev-acme-codepipeline') |
| Application Name | AAAAA (e.g. acme) |
| Environment Name | EEEEEE|
| Docker image repository | (e.g. tooltwist-acme) |
| Github user | (e.g. tooltwist) |
| Github repo | (e.g. acme) |
| Github branch | (e.g. master) |
| Github token | (e.g. 2cxxxxxxxxxxxxxxxxxxxx74bf85) |
| Healthcheck path | (e.g. /api/healthcheck) |
| Prefix | PPP- (e.g. 'v1-')|


Select _I acknowledge that AWS CloudFormation might create IAM resources_ on the final page and press _Create Stack_.




### What this creates

2x Roles (for CodeBuild, and CodePipeline)  
1x S3 bucket (for pipeline artifacts)  
1x CodeBuild project  
1x CodePipeline pipeline  



# Variations
**Pipeline Only**: If you want the build pipeline but you do not want to automatically deploy the Docker images it creates, you can delete the Deploy step of the pipeline.

**Not-Github**: If you want to use a non-Github source code repository, that is supported by AWS, you can do that by modifying the _Source_ step of the Code Pipeline. Use the instructions for _Source step fails_ below as a guide, but modify according to your repository type.

# What next?
Your build pipeline will now run, and you can watch it's progress at your [AWS CodePipeline Console](https://ap-southeast-1.console.aws.amazon.com/codesuite/codepipeline/pipelines?region=ap-southeast-1).

# Common Problems

#### Source step fails

It's common to get the source repository details wrong when provisioning the pipeline, but it is easily fixed.  
1. Click on _Edit_ to edit the pipeline.  
1. Click on _Edit_ to edit the Source step.  
1. Click on the pencil to edit the source step details.  
1. On the _Edit Action_ dialog press _Connect to Github_ and log in if required.  
1. Wait for the repository field to get loaded, and then select the repository and branch for the project.  
1. Press _Done_ and _Save_ and accept the changes.  
1. Back on the CodePipeline page press the _Release Change_ button to try building again.  

#### Build step fails

This indicates a problem building the Docker image using the project's Dockerfile. If you press on _Details_ and then the _Link to execution details_, you will see the logfile output of the build. Take note of where the build goes wrong - you may need the development team to [[check the Dockerfile|Preparing a Project for Deployment]].

<img src="https://user-images.githubusercontent.com/848697/80007286-a3052280-84f8-11ea-8460-d82537706a1f.png" height="220px">


#### Deploy step fails

The deploy step works by creating a new task definition for the ECS service, that refers to the Docker image just added to ECR. ECS will then start a task for the service using that new definition, wait for it to pass it's health check, then start routing traffic to it and then shut down the previous version of the task.

If the health check repeatedly fails then ECS tries to restart the Docker container (as a new task), and if multiple restarts fail, then the deploy step fails.

To find the problem, go to your [AWS ECS Console](https://ap-southeast-1.console.aws.amazon.com/ecs/home?region=ap-southeast-1#/clusters) and find the corresponding cluster and service.
1. Go to the service details, click on the _target group_ link, and confirm the health checks are failing.  
1. If you go to the service's tasks tab and click on _stopped_, you may see multiple restart attempts.
1. Select the latest stopped task and it will take you to the task details page. Under _Containers_ expand the details for your task, and if you scroll down to _Log Configuration_ you will find a link to see the log file for the task.

    If the Docker image works fine on a developer machine, the most common problem here will be due to an incorrect configuration. Check your configuration in your [AWS Secrets Manager Console](https://ap-southeast-1.console.aws.amazon.com/secretsmanager/home?region=ap-southeast-1#).

1. In difficult cases, you may need to access the ECS host to work out what is going wrong. Login to the server using the instructions at [[Accessing the remote environment]].

 
1. Check that the container is running on the correct port, and that the port exposed by the Dockerfile matches the port in the service definition. The following, with an unmapped port (in this case 4000) suggests an incorrect service definition.

    ![2020-04-23_08-02-29](https://user-images.githubusercontent.com/848697/80045109-129b0200-8539-11ea-9fd3-3b271fa31a8e.png)

    In this case you can go back to the Cloudformation stack for the service, and run a Stack update to change the port.

1. In the worst of worst cases you may need to login to your actual Docker image, where it is running in the environment. Login to the ECS host where the service is running, confirm it's there with `docker ps` and take note of the container id on the left. You can login to the container with `docker exec -it <imageId> /bin/bash`. If the container keep disappearing, you might need to increase the timeout on the target group's health check.




