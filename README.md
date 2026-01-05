# AWS IAM EC2 Tag-Based Access Control

## Overview
This project demonstrates how to implement **tag-based access control** for Amazon EC2 using **AWS IAM policies**.  
The policy allows full EC2 management actions only on instances that are tagged with a specific project name, while allowing read-only access to view all EC2 instances.

---

## Objective
- Implement **least-privilege access** in AWS
- Restrict EC2 actions based on **resource tags**
- Provide visibility to all EC2 instances without granting modification rights

---

## Tagging Strategy
| Key     | Value |
|--------|-------|
| Project | Alpha |

Only EC2 instances with this tag can be fully managed.

---

## IAM Policy Details

### Full EC2 Access (Tagged Resources Only)
- Allows all EC2 actions (`ec2:*`)
- Access is granted only if the EC2 resource has the tag `Project=Alpha`

### Read-Only Access (All EC2 Resources)
- Allows describing EC2 instances and tags
- Enables users to view all EC2 resources across the account

---

## IAM Policy
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowFullEC2ActionsOnTaggedInstances",
      "Effect": "Allow",
      "Action": "ec2:*",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "ec2:ResourceTag/Project": "Alpha"
        }
      }
    },
    {
      "Sid": "AllowDescribingAllInstances",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeTags"
      ],
      "Resource": "*"
    }
  ]
}
