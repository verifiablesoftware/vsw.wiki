These steps create the CI/CD pipeline from the code repository to a deployed task on an ECS server instance.

# Create an AWS IAM User

The CI/CD operation will run under this user, for which we grant specific permissions to perform this task, and those permissions only.

TODO: add specific permissions and group/role/policy setup.

# Create an Elastic Container Registry

This is the Docker image repository where built Docker images are pushed to, and from where our server instances fetch them during deployment.

The resulting repository will have an URI we will use later, of the form

URI: `<IAM-USER>.dkr.ecr.<REGION-ID>.amazonaws.com/<REPO-NAME>`

TODO: add specific steps for creating the ECR.

# Create an ECS Cluster

TODO: add specific steps for creating the cluster.

# Create a Service

* Launch type: EC2
* Cluster: <CLUSTER_NAME>
* Service name: <SERVICE_NAME>
* Service Type: DAEMON

# Create an Instance

TODO: add specific steps for creating the instance.

# Create a Deployment Task Definition

A Task Definition is a file in the code repository, named task-definition.json that instructs AWS how and where to deploy our Docker images.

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
                        "portMappings": [
                                {
                                        "containerPort": "8080",
                                        "protocol": "tcp"
                                }
                        ]
                }
        ],
        "volumes": [],
        "networkMode": "bridge",
        "memory": "512",
        "cpu": "256",
        "executionRoleArn": "arn:aws:iam::<IAM-USER>:role/ecsTaskExecutionRole",
        "family": "<TASK-DEFINITION-FAMILY_NAME>",
        "taskRoleArn": "",
        "placementConstraints": [],
        "pidMode": null
    }


TODO: add persistent storage mapping and correct network port mappings.

# Add IAM User Credentials to GitHub Secrets

As an admin user, add your IAM user key ID and secret key to the repository's secrets with the following key names:

* AWS_ACCESS_KEY_ID
* AWS_ACCESS_SECRET_KEY

# Add a GitHub Action

The action scripts, in YAML format, are located in the path .github/workflows/ and will specify the exact steps taken to pull code, test it, package it into a Docker image, push it to the ECR we've created and finally deploy it to our server instance.