# Project Roadmap

## Testing Improvement
* Tests for arbiter
* Tests for executor
* Tests for artifact backend
* Tests for futures

## Arbiter Improvement
* ~~Rewrite using 3.5 syntax~~

## Executors
* ~~Pipeline stage should use executor to execute~~
* ~~Executor server that consumes pipeline stage definitions~~
* ~~SQS Remote Executor~~
* ~~Remote SQS Executor Server~~
* Configurable executor based on pipeline definition (GPU/CPU. Not necessary now)

## Deployment
* ~~Create S3 artifact backend, utilizing local file backend for local caching~~
** ~~Utilize DynamoDB for metadata storage~~
* Basic EC2/CodeDeploy support in RedLeader
* Build RedLeader deployment capabilities into remote arbiter [Build Docker Image, Upload to ECR, pull down with CodeDeploy]

## Restartable Stages
* Define a restartable function artifact provider (user function takes references to input artifacts as well as all artifacts produced up until now). 
* Restart a stage if its production started, but was interrupted
* Utilize AWS spot instances to reduce cost of operation by 30-50%

## Streaming Artifact Contents
* Create ByteStream local file artifact provider

## GPU Support
* Create AMI built with nvidia drivers correctly configured
* Run docker image with nvidia-docker