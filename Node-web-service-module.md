From the assignment:

> [The customer is] currently hosting a customer facing web application on their on premise emnvironment based on a NodeJS application behind an NGINX reverse proxy. [...] All the above services are hosted on several virtual machines.

# Node app

In order to run the NodeJS app in AWS, there are several approaches:

1. EC2
2. ECS
3. EKS

Both 2 and 3 could make use of [FARGATE](https://aws.amazon.com/fargate/) to avoid managing instances at all.

## workload execution layer
### EC2

Provisioning EC2 instances creates costs based on the type (i.e. CPU/RAM/network capabilities) of instance, the duration for which these instances are used and other factors such as saving plans (s. https://aws.amazon.com/ec2/pricing/). Generally speaking, on-demand offers the greatest flexibility (you only need instances running when there are actual workloads) for the worst price. 

Running workloads directly on provisioned EC2 instances requires management of these instances. specifically, the instances need to be set up and configured via AMI (s. https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html) to run the desired workloads. This makes distributing the workloads efficiently and effectively challenging. In general, one workload does not map efficiently to an instance size, leading to unused resources which still have to be paid or some effort needs to taken to optimize. On top of all that, the instances and the AMI still need to be maintained from a security perspective.

EC2 offers auto scaling (s. https://aws.amazon.com/ec2/autoscaling/) to adapt the number of running instances to the actual required amount (within configurable limits). This is usually one of the first layers of cost saving whihc can be applied vs. on-prem.

### ECS

In order to mitigate the challenges with resource utilization, ECS provides clusters (s. https://docs.aws.amazon.com/AmazonECS/latest/developerguide/clusters.html) which can be used on top of EC2 instances or FARGATE (or others, e.g. on-prem https://aws.amazon.com/outposts/). In order to use this approach, the same underlying cost model applies for EC2, but since _containerized_ workloads are placed automatically on available matching (in terms of resources required by the workload vs. resources available on the instance) instances, the utilization of instances is usually much higher. This can be thought of as a second layer of cost savings vs. on-prem if the on-prem solution does not utilise a similar approach. Of course, in our actual use case everything is virtualized on-prem, thus **ECS on EC2 would be the closest representation of the status quo**.

### EKS

If kubernetes is desired, EKS provides a managed k8s as a service. Differences compared to ECS include minor pricing details and IAM integration among others. For the given use case, EKS seems to not be indicated at the moment.

## workload execution back end

### EC2

This back end and the associated costs (as outlined above) lends itself to be utilised for steady and predictable loads. Since options exist to lower the price per instance-hour with plans and reserved instances, this type of back end should be utilised as the core of the execution back end if the maintenance of the instances is not a problem. With on-demand and spot pricing, load spikes can be addressed, but the time to initialize an instance from scratch is in the order of minutes usually.

### FARGATE

FARGATE eliminates the use of self-managed instances, instead a pool of AWS-managed resources is used to execute workloads. This is particularly useful if instance maintenance is not possible or desired or demand is generally unpredictable. In order to run workloads on FARGATE, CPU and memory requirements need to be explicitly provided.

### Outposts

If the on-prem servers are still available for workload execution, Outposts offers a way to utilise these resources for the time being and gradually shift to other back end options.

## load balancing

Best practice includes terminating SSL at the load balancer and using HTTP only in internal VPCs (e.g. from LB to service instance in ECS) and redirecting incoming requests to the LB from HTTP to HTTPS. This can be achieved using an [application load balancer](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/load-balancer-types.html#alb). The ALB is also capable of distributing requests to instances (also across availability zones) based on health and utilization of the instances. Furthermore, ALBs support HTTP/2 and WebSockets (which may or may not be already a part of the NodeJS app).

### auto-scaling

For automatic scaling of the amount of running service instances, the load balancer needs to be [attached to an auto-scaling group](https://docs.aws.amazon.com/autoscaling/ec2/userguide/attach-load-balancer-asg.html). The [ASG](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/autoscaling_group) itself will then determine minimum and maximum amount of instances among other things.

## static files (assets & front end)

Since the reverse proxy is listed as a front for the NodeJS app only and the inner working s of the NodeJS app are not elaborated upon, the need for static file serving is not known. However, most web apps have some form of static files which need to be made available. In general, serving static files via any of the options above is possible. In practice, other options might be better suited and hence more cost-efficient depending on functional and non-functional requirements. Static file serving will not be addressed separately in the MVP, but it is strongly recommended to address this topic with the client to evaluate the actual needs in order to provide the most adequate approach (e.g. CloudFront + S3 for CDN).

# Design decision

In order to keep it simple, for the MVP milestone the NodeJS service workload should be configured to run on ECS via FARGATE. This simplifies the setup and maintenance quite dramatically as it does not require EC2 instances. ECS also integrates with an ALB for load balancing purposes. The load balancer as well as an auto-scaling group should also be part of the Node app module. Only HTTP traffic is considered for the MVP.

If on-prem capacity is still available, it seems worthwhile to investigate Outposts.

Further clarification regarding static file hosting is advised.

![](https://raw.githubusercontent.com/PiMastah/sentia-public-cloud-recruitment/master/diagrams/ENV%20network.svg)