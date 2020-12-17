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


## Activities

### Dec 11

* 30min [Brainstorming ](https://github.com/PiMastah/sentia-public-cloud-recruitment/wiki/Brainstorming-Dec-11)
* 30min refinement of the above

### Dec 13

* 20m setup AWS account, create git repo
* 10m outline wiki structure
* 30m wiki: Environments
* 15m configuration for issues
* 5m planning: Environments

### Dec 14

* 45m wiki: Node web service
* 5m planning: Node web service
* 15m wiki: CRON server
* 5m planning: CRON server
* 45m implementation: account setup
* 120m implementation: web service

### Dec 15

* 30m wiki: FTP
* 5m planning: FTP
* 30m implementation: FTP
* 1h wiki: MongoDB

### Dec 15

* 1h wiki: add diagrams to showcase select concepts

### Dec 17

* 30m wiki: update diagrams