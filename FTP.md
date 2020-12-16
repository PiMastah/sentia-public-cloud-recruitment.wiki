From the assignment:

> They are ustilizing [...] an FTP server for document storage. [...] All the above services are hosted on several virtual machines.

The approach taken to migrate the existing infrastructure to the cloud is two-fold:

1. Content Migration
2. User Migration

The SFTP 

## Content Migration

### Target

The desired storage solution for the file contents in the MVP is [S3](https://aws.amazon.com/s3/). S3 provides a number of useful features (some which can be leveraged in the future), such as extremely high availability, competitive costs, lifecycle policies, IAM integration and encryption. Furthermore, S3 provides a way of making these files easily accessible for other services as well.

## User Migration

### User permissions

For the MVP, users will be created using a list of user names and SSH keys for SFTP access via [AWS Transfer](https://aws.amazon.com/aws-transfer-family/). This provides a simple enough solution for MVP purposes and can be extended later on. More research would be required exactly on what options are available, but some sort of SSO solution integration comes to mind.

## Nice to haves / out of scope for MVP

* Route 53 integration to re-route existing FTP server address to the new location
* FTP & other protocols
* transfer via VPC only
* other user auth flows

## Design Decision

For the MVP, a single S3 bucket will contain the files for the FTP server. Only SFTP as described above will be supported. AWS Transfer will be used to provide the SFTP functionality.

![](https://raw.githubusercontent.com/PiMastah/sentia-public-cloud-recruitment/master/diagrams/FTP.svg)