3 envs

main account for billing, sub account per env
-> users can have different permissions for different envs with the same user account
-> envs are separate by default
-> CI/CD ?

customer facing NodeJS application
-> EC2, ECS on EC2, ECS on FARGATE
-> EKS / no EKS
-> capabilities other than HTTP/S?
--> e.g. sending emails?
-> Front end delivery?

Front end?
-> S3 + CloudFront (also for assets)

App user management?
-> Cognito
-> federated identites?

NGINX reverse proxy
-> ALB
--> HTTPS redirect
-> API GW - efforts?
--> CloudFront for better edge repsonses?
-> auto-scaling group
--> availability zone distribution?
--> multiple regions?

MongoDB cluster
-> self-managed cluster
-> managed 3rd-party service
-> migrate to dynamoDB
--> global tables?

FTP server
-> AWS Transfer for SFTP + S3
--> one time user migration

cron server Bash and Python
-> efforts depending on existing CI/CD for those, might be part of Node-App?
--> CloudWatch Events + lambda to call web app endpoint
--> CloudWatch Events + lambda to execute tasks directly (timeout limits apply)
--> CloudWatch Events + tasks as docker containers

exporting all application and infrastructure logs to an ElasticSearch Cluster
-> CloudWatch Logs subscription

ElasticSearch Cluster
-> managed? else Elasticsearch Service
-> access to VPC via security groups

access to the Kibana dashboard
-> kibana service

Disaster Recovery
-> avilabilty/up time demands (amount of 9s? 99% 99.9%? 99.99%?)
--> monitoring/alerting
--> auto scaling
--> down time due to deployments/migrations
--> Backups
--> intra-/inter-AZ replicas
--> component isolation
--> resiliency testing
--> RTO/RPO tradeoffs -> DR strategy

Internal user management
-> IAM
--> MFA

Alerting/Monitoring
-> CloudWatch Alarms
--> SNS App2Person ?

Networking / VPC
-> IP ranges
-> security groups
-> NAT

CI/CD ?
-> 3rd party?
-> S3 -> AWS CodeDeploy
-> AWS CodeCommit -> AWS CodeDeploy
-> rolling updates (ASG? LB targets? CW origins?)
-> Logging to CW with CodeCommit/CodeDeploy?
--> CloudTrail -> CloudWatch -> ES
-> versioning