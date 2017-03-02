# Project Roadmap

## Testing Improvement
* Improve tests for arbiter
* Improve tests for executor
* Improve tests for artifact backend
* Improve tests for futures
* Testing: wait for code deploy app to deploy (redleader codedeploy manager new functionality), then test a task


## Code Quality Improvement
* Create, pass around AWSContexts

## Arbiter Improvement
* ~~Rewrite using 3.5 syntax~~

## Executors
* ~~Pipeline stage should use executor to execute~~
* ~~Executor server that consumes pipeline stage definitions~~
* ~~SQS Remote Executor~~
* ~~Remote SQS Executor Server~~

## Deployment
* ~~Create S3 artifact backend, utilizing local file backend for local caching, Utilize DynamoDB for metadata storage~~
* ~~Basic EC2/CodeDeploy support in RedLeader~~
* ~~Build Pipetree Cluster Functionality~~
* ~~Build & launch docker image on server~~
* ~~Eventually: Build image, upload to docker hub, pull down to server~~

## CLI
* ~~CLI Support for pipetree cluster create/destroy~~
* ~~CLI Support for pipetree cluster run~~
* ~~CLI support for pipetree cluster logs~~

## Usability
* ~~Redleader prettify resource names (hash -> english dict lookup)~~
* ~~Automatically create cloudwatch log group pipetreeContainerLogs~~
* ~~Refinement of local file sourcing~~
* ~~Refinement of executor argument passing~~



## Local/Cluster
* Eventually: Allow local computer to function as node in cluster
* Local files, parameter and grid search artifacts should be produced locally.


## Pipeline runs
* `pipetree pipeline inspect` should yield real-time status for all stages.
* `pipetree pipeline inspect` should also broadly display artifact info (like `pipetree artifacts inspect`)

* ~~`pipetree cluster run` should output a unique pipeline run ID~~
*  ?DynamoDB Storage of Pipeline Runs?


## Final artifact inspection
* `pipetree artifacts inspect` should list artifact info (# artifacts, sizes) & metadata (max/min/mean/last) for various stage runs (identified by time and pipeline run ID)


## Fanout
* ~~On fanout stages, generate input artifacts with metadata of the form: fanout_parameters: { stage_name_parameter_A: 42 }~~
* ~~Upon executing any stage, group input artifacts by the hash of their fanout_parameters. ~~
* ~~Create a new execution of the current stage for each group of input artifacts above. Each execution of the stage will retain these fanout_parameters for their output artifacts.~~
* Fanout types: GridSearch, Map

## Fan-in
* Fan in simply eliminates one or more fanout_parameters from consideration when grouping. 
* For example, you could fan-in on stage_name_parameter_A and receive all input artifacts regardless of their value for that fan-in parameter. 

## Cluster update functionality
* Redleader update stack functionality
* Incorporate into pipetree/cluster and CLI

## Monitoring
* Record entire pipeline runs, storing references to stage runs within each.
* CLI live output of stage progress, logs

## Logging
* Implement special pipetree.log functionality that ties a log message to a particular stage run.
* ~~Use CloudWatch logs for general output~~

## Lambda/t2.nano arbiter
* Launch arbiter on lambda or t2.nano
* CLI control: start/stop pipeline run will destroy arbiter server or stop lambda execution

## Code version management
* Create versioned-code pipeline stage. Package & hash source directory, forming artifact that gets fed into executor stage. 
* Create github-versioned-code pipeline stage. Same as above, but utilizes github commit hash rather than code hash. 

## Web Interface
* View pipeline runs & aggregated artifact metadata for various stages
* View stage run statistics (runtime, # artifacts produced, artifact sizes)
* Easily observe how fanout parameters affect artifact metadata

## Sandbox mode
* Maybe local arbiter etc is enough? Basically need testing environment.
* Spinup remote server with jupyter notebook

## Restartable Stages
* Define a restartable function artifact provider (user function takes references to input artifacts as well as all artifacts produced up until now). 
* Restart a stage if its production started, but was interrupted
* Utilize AWS spot instances to reduce cost of operation by 30-50%

## GPU Support
* Create AMI built with nvidia drivers correctly configured
* Run docker image with nvidia-docker