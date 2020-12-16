References

* https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html
* https://medium.com/slalom-build/aws-multi-account-architecture-with-terraform-yeoman-and-jenkins-7fd42ddcdda8

Goals

* Provide environment separation
* Provide basic security sandbox per environment
* Integration for human user management
* Allow sharing resources across environments where required

Topics to consider

* security
* CI/CD
* accounting

Approach

* one root organization - https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/organizations_organization
* one account per environment (assumption: only one team working on project) - https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/organizations_account
* one terraform workspace per environment
* components as configurable modules, re-used across workspaces

![](https://raw.githubusercontent.com/PiMastah/sentia-public-cloud-recruitment/master/diagrams/Org%20structure.svg)