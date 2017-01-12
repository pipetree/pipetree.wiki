# Project Roadmap

## Testing Improvement
* Tests for arbiter
* Tests for executor
* Tests for artifact backend
* Tests for futures

## Arbiter Improvement
* Rewrite using 3.5 syntax

## Executors
* ~~Pipeline stage should use executor to execute~~
* Remote Executor that wraps any local executor with a simple web server
* Configurable executor based on pipeline definition

## Deployment
* Create a local docker executor that runs a remote executor inside a docker environment locally
* Create S3 artifact backend, utilizing local file backend for local caching
* Determine EC2/CodeDeploy provisioning architecture
* Incorporate EC2/CodeDeploy tooling into RedLeader
* Determine inter-server communication architecture (SQS?)
* Build deployment capabilities into remote arbiter

## GPU Support
* Create AMI built with nvidia drivers correctly configured
* Run docker image with nvidia-docker