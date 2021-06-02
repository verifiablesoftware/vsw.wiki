
# Workflow

The CI/CD workflow consists of the following steps:

1. Specify runner environment and running conditions
1. Login to AWS
1. Build and tag Docker image
1. push image to container registry
1. deploy the image
1. run tests (on devel branch only)

Note that we don't shut down the development version of the service, in case we want to work on the test cases afterwards.

# Inside the pipeline definition script

The pipelines are defined in the repository under path .github/workflows/. It contains two YAML format files, main.yml and dev.yml, for the master and development branches respectively. 

Let's take a closer look at the devel branch script, dev.yml.

The start of the script describes that we run the pipeline each time code is pushed to branches other than master.  We also specify that a pipeline can be run manually if necessary (workflow_dispatch:). In the master branch action script, instead of "branches-ignore:", we use just "branches:".

    ---
    name: Deploy devel branch
    on:
      push:
        branches-ignore:
          - master
    
      workflow_dispatch:

When the pipeline is activated, we specify it to run on Ubuntu version 18.04, and then specify the steps taken to run through it. Most if not all steps in the pipeline make use of GitHub's library of Actions snippets.

    jobs:
    
      deploy:
        name: Deploy devel
        runs-on: ubuntu-18.04
    
        steps:

The first step, obviously, checks out the code in the repository our pipeline script is in.

          - name: Checkout
            uses: actions/checkout@v2

We then tell the GitHub runner that we get our login credentials from repository secrets we've set up in the Settings section of the repository, that our environment is running on the us-east-2 region, and perform the login.

          - name: Configure AWS Credentials
            uses: aws-actions/configure-aws-credentials@v1
            with:
              aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
              aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
              aws-region: us-east-2
    
          - name: Login to Amazon ECR
            id: login-ecr
            uses: aws-actions/amazon-ecr-login@v1

Now we specify the name of the image registry where we'll push the Docker image we'll build. We then run a piece of shell script that builds the image using the file Dockerfile.dev (on master branch, just Dockerfile) at the root of the code repository, tags it in a specific manner for AWS, and pushes it into the registry.

          - name: Build, tag, push image to ECR
            id: build-image
            env:
              ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
              ECR_REPOSITORY: vsw-repo-dev-repository
              IMAGE_TAG: ${{ github.sha }}
            run: |
              docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG -f Dockerfile.dev .
              docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
              echo "::set-output name=image::$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG"

Then we tell the runner that we'll be using the configuration from task-definition-dev.json at the root of the code repository (for the master branch, task-definition.json) to deploy; this creates a new versioned copy of the JSON file on AWS. Task definition files are explained in more detail in the pipeline setup document.

          - name: Fill in new image ID in task definition
            id: task-def
            uses: aws-actions/amazon-ecs-render-task-definition@v1
            with:
              task-definition: task-definition-dev.json
              container-name: vsw-repo
              image: ${{ steps.build-image.outputs.image }}

Now we can deploy the image to our cluster, to run under one of our defined services (stable and devel), and wait until we get confirmation that the service has been started.

          - name: Deploy task definition
            uses: aws-actions/amazon-ecs-deploy-task-definition@v1
            with:
              task-definition: ${{ steps.task-def.outputs.task-definition }}
              service: vsw-service-dev
              cluster: vsw-cluster
              wait-for-service-stability: true

Now that the service is running, we can run our test cases, located under the tests/ directory. No further action is necessary; the test loop will return an error if a test is written to stop the testing when a case doesn't pass, and this will cause the pipeline to report a failure. 

This section is left out of the master branch Actions script, since we should be merging only working code into master.

          - name: Run test loop
            id: run-tests
            run: |
              cd tests
              ./run

