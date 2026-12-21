AWS Shared File Storage and Automated Backup Using EC2, EFS and S3

Project Overview

This hands-on project demonstrates shared file storage across multiple Amazon EC2 instances using Amazon Elastic File System (EFS), with automated backups to Amazon S3 using Linux Cron.

Two Amazon Linux 2023 EC2 instances were deployed in separate Availability Zones within a custom Amazon VPC. Both instances mounted the same Regional EFS file system, allowing shared access to files.

A scheduled backup job was configured on one EC2 instance using Linux crontab and the AWS S3 sync command.

Architecture

- Amazon VPC – Custom networking environment.
- Amazon EC2 – Two Amazon Linux 2023 instances in separate Availability Zones.
- Amazon EFS – Regional shared file system mounted on both EC2 instances.
- Amazon S3 – Backup destination.
- Linux Cron – Scheduled backup automation configured on one EC2 instance.
- AWS CLI – S3 synchronisation command used by the backup job.
- AWS IAM – Permissions for EC2 to access S3.

Architecture Workflow

1. Create a custom VPC and configure networking.
2. Launch two EC2 instances in separate Availability Zones.
3. Create a Regional EFS file system.
4. Mount the same EFS file system on both EC2 instances.
5. Verify shared file access between the instances.
6. Configure the required permissions for S3 access.
7. Use the S3 sync command to synchronise EFS files to an S3 bucket.
8. Configure Linux crontab on one EC2 instance to execute the backup job automatically.

##Architecture
![AWS Architecture Diagram](aws-efs-architecture.jpeg)

Key Implementation Details

Shared File Storage - Both EC2 instances mounted the same Regional EFS file system. Files created on one instance were accessible from the other instance.

Automated Backup - A scheduled backup job was configured on one EC2 instance using Linux crontab.

The backup process uses the AWS S3 sync command to synchronise files from the EFS mount directory to an S3 bucket.

The backup was configured to run every minute for learning and testing purposes.

Backup Architecture - Only one EC2 instance executes the scheduled backup job, avoiding unnecessary overlapping backup executions from both instances.

Technologies Used

- Amazon EC2
- Amazon EFS
- Amazon S3
- Amazon VPC
- AWS IAM
- AWS CLI
- Amazon Linux 2023
- Linux Cron
- Shell scripting

Learning Outcomes

- Configuring AWS networking using a custom VPC.
- Deploying EC2 instances across Availability Zones.
- Configuring Regional EFS and mounting shared storage.
- Understanding Linux file systems and mount points.
- Using AWS permissions for S3 access.
- Synchronising files between EFS and S3.
- Automating Linux tasks with crontab.
- Understanding cloud storage and backup workflows.

Project Status

The shared storage and scheduled backup workflow were tested successfully. AWS resources were subsequently deleted after the learning exercise to avoid unnecessary ongoing charges.

Future Improvements

- Implement backup logging and error handling.
- Enable and test S3 versioning.
- Test restoring files from S3.
- Add backup monitoring and notifications.
- Explore AWS DataSync as an alternative managed transfer service.

Author

Gowtham

AWS Cloud Infrastructure Learning Project
