From the assignment:

> They also maintain a cron server, mostly Bash and Python scripts, relevant to a small amount of jobs that need to be executed a few times per day (no more than once per hour). All the above services are hosted on several virtual machines.

## Scheduling

In order to schedule tasks at regular intervals using CRON expressions, [CloudWatch Events](https://docs.aws.amazon.com/AmazonCloudWatch/latest/events/WhatIsCloudWatchEvents.html) provides the engine to trigger a variety of handlers. Of particular interest for providing the on-prem CRON functionality are the following:

1. Lambda functions
2. ECS Tasks

### Lambda functions

[Lambdas](https://aws.amazon.com/lambda/) allow code execution in many programming languages, among others Python (2.7 and 3.[6-9]). The infrequent execution of the CRON tasks makes Lambda at least an option to consider. However, in on-prem/uncontainerised practice, most CRONs operate in a similar environment w.r.t. permissions and codebase as the main application. Replicating such an environment in a Lambda function can be challenging.

### ECS Tasks

Configured ECS tasks can be triggered via CRON expression. This allows code execution in a custom, containerised environment. Consequently, executing Python and Bash scripts is as straight-forward as execution in the same permission scope and code base. By reusing the docker image for the web service task with another command (e.g. `npm run start` vs `npm run script`) as well as the same or a similar IAM policy, this behavior can be replicated.

As a best-practice and general goal, it should be desired to restrict each task in terms of permissions it receives to exactly the ones it requires. Additionally, the environment for each job can also be optimised to only include the required parts (e.g. by providing optimized images) for improved execution speed and resource efficiency.

## Design decision

Run CRONs as ECS tasks triggered by CloudWatch Events.

Provide a CRON terraform module which contains all relevant CRONS (instances of the module below).

Provide a terraform module which creates a CloudWatch Event Rule to schedule an ECS task based on at least a provided container image & version, command, role/policy and CRON expression.

CRON tasks can then be executed similarly to the web service approach (s. below) and will be started via CloudWatch Event trigger.

![](https://raw.githubusercontent.com/PiMastah/sentia-public-cloud-recruitment/master/diagrams/ENV%20network.svg)