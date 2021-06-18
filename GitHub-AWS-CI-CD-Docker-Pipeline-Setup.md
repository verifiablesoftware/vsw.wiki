These steps create the CI/CD pipeline from the code repository to a deployed task on an ECS server instance.

# Create an AWS IAM User

The CI/CD operation will run under this user, for which we grant specific permissions to perform this task, and those permissions only.

TODO: add specific permissions and group/role/policy setup.

# Create an Elastic Container Registry

This is the Docker image repository where built Docker images are pushed to, and from where our server instances fetch them during deployment.

The resulting repository will have an URI we will use later, of the form

URI: `<IAM-USER>.dkr.ecr.<REGION-ID>.amazonaws.com/<REPO-NAME>`

We create two repositories, vsw-repo-repository and vsw-repo-dev-repository for stable ("production") and development versions.

## Build initial images

We're about to setup a cluster and services to run in it. To be able to setup the services, we need to have an already built Docker image in each of our ECR repositories, so let's build those initial images first.

In the directory containing the contents of vsw-repo, we'll build the images. To tag the images properly, we first need to get the image repository URI's from our Amazon ECR web page and use them in the commands below:

    $ docker build -t <IAM_USER>.dkr.ecr.<REGION_ID>.amazonaws.com/vsw-repo-dev-repository:0.0.1 -f ./Dockerfile.dev .
    $ docker build -t <IAM_USER>.dkr.ecr.<REGION_ID>.amazonaws.com/vsw-repo-repository:0.0.1 -f ./Dockerfile .

## Populate the container repositories

Then we login to ECR for pushing the created containers into the registries. This step requires us to have the AWS CLI tool installed and configured with our IAM user ID and region.

    $ aws ecr get-login-password --region <REGION_ID> | docker login --password-stdin -u AWS https://<IAM_USER>.dkr.ecr.<REGION_ID>.amazonaws.com

    $ docker push <IAM_USER>.dkr.ecr.<REGION_ID>.amazonaws.com/vsw-repo-dev-repository:0.0.1
    $ docker push <IAM_USER>.dkr.ecr.<REGION_ID>.amazonaws.com/vsw-repo-repository:0.0.1

Now, we're ready to proceed.

# Create an ECS Cluster

We create a cluster named vsw-cluster, type ec2.

# Create a Service

Note: Create Task Definition first. It is required for creating services.

We will create two services, vsw-service and vsw-service-dev, for long term "production" instance and a devel instance to which we'll deploy versions pushed into branches other than master/main. We also need a service named vsw-service-tails for the tails component of the service.

When you click on the cluster name on the ECS main page, you'll get some basic information about the cluster. Under it there are tabs called Services, Tasks, ECS instances, etc. Click the Services tab if it's not already active, and underneath it you'll find the Create button. For each services, enter the following values:

* Launch type: EC2
* Cluster: <CLUSTER_NAME>
* Service name: <SERVICE_NAME>
* Service Type: DAEMON

Using the DAEMON type means we're not doing any load balancing, but instead we shut down the currently running instance and start the newest one.

# Create an Instance

We create a server instance of type t2.small that has enough resources (1 CPU core, 2 GB RAM and 30 GB disk) for our use, and attach it to our cluster.

# Create a Deployment Task Definition

A Task Definition is a file in the code repository that instructs AWS how and where to deploy our Docker images.

Here's a task definition template. Items within < > are to be replaced with actual values.

    {
        "requiresCompatibilities": [
                "EC2"
        ],
        "inferenceAccelerators": [],
        "containerDefinitions": [
                {
                        "name": "<IMAGE-NAME>",
                        "image": "<IAM-USER>.ecr.<REGION-ID>.amazonaws.com/<REPO-NAME>/<IMAGE-NAME>:latest",
                        "resourceRequirements": null,
                        "essential": true,
                        "mountPoints": [
                                {
                                        "sourceVolume": "wallet-stable",
                                        "containerPath": "/home/indy/.indy_client",
                                        "readOnly": false
                                }
                        ]
                }
        ],
        "volumes": [
                {
                        "name": "wallet-stable",
                        "dockerVolumeConfiguration": {
                                "scope": "shared",
                                "autoprovision": true,
                                "driver": "local"
                        }
                }
        ],
        "volumes": [],
        "networkMode": "host",
        "memory": "512",
        "cpu": "256",
        "executionRoleArn": "arn:aws:iam::<IAM-USER>:role/ecsTaskExecutionRole",
        "family": "<TASK-DEFINITION-FAMILY_NAME>",
        "taskRoleArn": "",
        "placementConstraints": [],
        "pidMode": null
    }

We create two task definitions, one for deploying a stable version and one for the most recent developer version. These files are named task-definition.json and task-definition-dev.json, and they're located in the root directory of the code repository. The differences between the two are the persistent volume name (wallet-stable vs wallet-dev), the image repository path and the task definition family name (vsw-repo-task-definition vs vsw-repo-task-definition-dev).

For keeping wallet data across restarts and updates, we create two persistent volumes, one for the stable version and one for development builds and testing.

Note, we use host mode networking to avoid tweaking Docker container network mapping parameters.



# Add IAM User Credentials to GitHub Secrets

As an admin user, add your IAM user key ID and secret key to the repository's secrets with the following key names:

* AWS_ACCESS_KEY_ID
* AWS_ACCESS_SECRET_KEY

# Add a GitHub Action

The action scripts, in YAML format, are located in the path .github/workflows/ and will specify the exact steps taken to pull code, test it, package it into a Docker image, push it to the ECR we've created and finally deploy it to our server instance.

We have two scripts, main.yml and dev.yml for stable and devel branches. Currently the differences between the two are

* the first is triggered by pushing to the master branch and the second by pushing to any other branch
* the first pushes the created Docker image to vsw-repo-repository, the second to vsw-repo-dev-repository
* the first deploys to the vsw-service service in the cluster vsw-cluster, the second to the vsw-service-dev service
