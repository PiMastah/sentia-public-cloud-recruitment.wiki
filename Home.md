Welcome to the sentia-public-cloud-recruitment wiki!

This project uses
* terraform to provide AWS resources

## Architecture Overview

![](https://raw.githubusercontent.com/PiMastah/sentia-public-cloud-recruitment/master/diagrams/Org%20structure.svg)

![](https://github.com/PiMastah/sentia-public-cloud-recruitment/blob/master/diagrams/ENV%20network.svg)

## Topics

* [Environments and general structure](https://github.com/PiMastah/sentia-public-cloud-recruitment/wiki/Root-account-&-environments)
* Modules
  * [node web service](https://github.com/PiMastah/sentia-public-cloud-recruitment/wiki/Node-web-service-module)
  * [MongoDB cluster](https://github.com/PiMastah/sentia-public-cloud-recruitment/wiki/MongoDB-Cluster)
  * [FTP](https://github.com/PiMastah/sentia-public-cloud-recruitment/wiki/FTP)
  * [CRON server](https://github.com/PiMastah/sentia-public-cloud-recruitment/wiki/CRON-server)
  * Logging
    * central AWS account for log aggregation
    * ElasticSearch cluster
    * CloudWatch integration
    * Kibana service & access
  * Security
    * Networking / VPC
    * IAM users
    * Secrets Manager
  * CI/CD
  * Alerting/Monitoring
  * Disaster Recovery / Business Continuity

## Activity log

Can be found (here)[https://github.com/PiMastah/sentia-public-cloud-recruitment/wiki/Activity-Log]