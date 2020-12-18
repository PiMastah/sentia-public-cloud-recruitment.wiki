From the assignment:

> They are ustilizing a MongoDB cluster for storing data [...]. All the above services are hosted on several virtual machines.

> * utilize managed services as much as possible

## MongoDB and AWS

There currently is no AWS managed service that maps seamlessly to an on-prem MongoDB cluster. In order to provide a solution for the customer, there are the following options:

1. Self-manage a MongoDB cluster
2. Utilise a managed service such as [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
3. Change data storage service to e.g. RDS or DynamoDB

## Self-managed MongoDB

In a way similar to [the web service](https://github.com/PiMastah/sentia-public-cloud-recruitment/wiki/Node-web-service-module), the MongoDB cluster could be hosted on EC2/Fargate (via ECS/EKS). The overhead of this solution may or may not be worthwhile depending on a multitude of factors. This solution offers every degree of control, but also introduces demands on the infrastructure side. Usually, this is not part of the business focus and small and medium sized operations are usually not suited for this approach.

## Managed service

A managed service leverages a lot of the usual cloud benefits (scalability, flexible pricing according to usage, availability, responsiveness). The obvious catch is that the pricing includes a premium on top of the actual underlying resource cost due to vendor margins. Usually, only enterprises of a certain size and/or with capabilities in infrastructure topics can compete with adequately priced managed services.

## RDS/DynamoDB

In both cases, the whole data modeling of the consuming applications would likely need to be changed. This requirement and the necessary migration alone are usually excluding criteria to consider such a step under normal circumstances (size, maturity and quality of the code base do factor in). The main benefit of this approach would be the integration with other AWS services which both RDS and DynamoDB offer.

## Design decision

For the MVP, the assumption is that a managed solution is utilized. MongoDB Atlas provides a [terraform provider](https://registry.terraform.io/providers/mongodb/mongodbatlas/latest/docs) which simplifies the setup to a point where it will not be included in the MVP.

The connectivity between the web app security group and the MongoDB Cluster can be managed via [IP whitelisting](https://registry.terraform.io/providers/mongodb/mongodbatlas/latest/docs/resources/project_ip_whitelist), which supports AWS security groups.
The web application should then be able to connect to MongoDB Atlas via a connection string which can be derived from a [database user](https://registry.terraform.io/providers/mongodb/mongodbatlas/latest/docs/resources/database_user) resource.

In the picture below for the MVP architecture, internet connectivity for each service task instance could be provided through the NAT GW -> Internet GW route. Alternatively, as described above, for a more sophisticated solution, the service security group can be connected with the IP whitelisting resource mentioned.

TBD: One cluster per env or one cluster for all envs?

![](https://github.com/PiMastah/sentia-public-cloud-recruitment/blob/master/diagrams/ENV%20network.svg)