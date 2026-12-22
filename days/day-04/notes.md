
# Day 3 field report: ClaimDesk's server, built from code

## 1. Summary for Ramesh

Ramesh, I successfully rebuilt ClaimDesk's AWS infrastructure using Terraform, which means the required cloud resources can be recreated from configuration instead of being set up manually. I recreated the EC2 server, its security group (the network access rules), and the S3 bucket used for document storage. I verified the application from my laptop and received an `HTTP 200 OK` response, confirming that it was responding successfully. Access is controlled by the security group's configured IP restriction, rather than being intentionally open to the entire internet. The rebuild proves that the infrastructure can be recreated, but it does not automatically recover documents or application data from the previous environment.

## 2. What I did

### Job A: a home for claim documents

- **My "Plan: ..." line:** `Plan: 1 to add, 0 to change, 0 to destroy.`
- **Why it matters to Meridian:** I added an Amazon S3 bucket, which is a cloud storage location for files. This gives Meridian a separate place to store claim documents instead of depending only on the EC2 application server. Keeping document storage separate from the server makes the storage easier to manage and allows it to remain independent when the application server is replaced.

### Job B: somebody left the door open

- **What `terraform plan` showed me (one or two lines):** I manually changed the security group to allow HTTP traffic on port 80 from `0.0.0.0/0`, which means any public IP address could attempt to connect. Terraform detected this difference between the actual AWS resource and the configuration and proposed restoring the configured security group rule.
- **What I would ask before closing the door at a real client:** I would ask Ramesh's team who needs to access ClaimDesk, which office or system they connect from, and whether any external users require access. I would verify the approved IP addresses and business requirements before applying the restriction, so legitimate users are not accidentally locked out.

### Job C: the handover test

- **How long the rebuild took:** The rebuild completed successfully. I did not record the exact elapsed time, so I would not report an estimated duration as a measured result.
- **What came back, and what did not:** Terraform recreated the EC2 instance, security group and S3 bucket. I verified that the application was responding successfully with `HTTP 200 OK`. However, the previous claim documents and application data were not restored by recreating these resources. A separate backup and recovery process would be needed to bring that data back.

## 3. One risk I see

A key risk is that recreating the infrastructure does not guarantee recovery of Meridian's claim documents. The S3 bucket can be recreated successfully but may be empty if the original documents were not backed up or copied separately. Losing claim documents could affect claim processing and the team's ability to access customer records. Before relying on this setup in production, I would check whether S3 versioning and backups are configured, whether documents can be restored, and whether a recovery test has been completed.

## 4. How I used AI

- **The most useful question I asked, and what I learned:** I used AI to understand how Terraform can recreate infrastructure and detect changes made directly in AWS. I learned that Terraform compares the configuration with the actual infrastructure and displays the required changes in a plan before applying them.
- **One thing the AI told me that I checked in my own terminal, and what I found:** I checked whether Terraform could detect a manual security group change. After opening port 80 to all public IP addresses, I ran `terraform plan`. The terminal showed that the actual security group differed from the configuration and proposed correcting the difference. This confirmed the explanation through an actual AWS change.

## 5. One problem I hit

I initially attempted to create the AWS resources in the Mumbai region (`ap-south-1`), but the AWS account's organization policy blocked the operation. This showed that having valid AWS credentials does not necessarily mean every region is available to an account. I changed the deployment region to Sydney (`ap-southeast-2`) and successfully created the required resources there. This resolved the deployment issue and taught me to check account-level region restrictions before troubleshooting Terraform configuration.