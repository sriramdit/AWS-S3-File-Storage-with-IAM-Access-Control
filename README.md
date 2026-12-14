
# AWS S3 File Storage with IAM Access Control

## 1. Project Overview
This project demonstrates how to create an AWS S3 bucket and manage file upload permissions using IAM users and policies.

## 2. AWS Services Used
- Amazon S3
- AWS IAM

## 3. Project Objectives
- Create an S3 bucket.
- Create two IAM users.
- Allow User 1 to upload files.
- Restrict User 2 from accessing the S3 bucket.
- Verify access permissions.

## 4. Implementation Steps
1. Created an S3 bucket named `sriram-iam-access-project-2026`.
2. Created two IAM users.
3. Created a custom IAM policy.
4. Attached the policy to User 1.
5. Logged in as User 1 and successfully uploaded a file.
6. Logged in as User 2 and verified access was denied.

## 5. IAM Permissions
- `s3:ListAllMyBuckets` – Allows listing bucket names.
- `s3:ListBucket` – Allows listing objects in the selected bucket.
- `s3:PutObject` – Allows uploading files to the selected bucket.

User 2 has no S3 permissions attached.

## 6. Project Results
- User 1: Successfully uploaded a file to S3.
- User 2: Access denied when attempting to access or upload to the bucket.

## 7. Project Files
- `s3-upload-policy.json` – IAM permission policy.
- `screenshots/` – Project implementation screenshots.
- `README.md` – Project documentation.

## 8. Conclusion
Successfully implemented AWS S3 access control using IAM policies. User 1 can upload files, while User 2 is restricted from accessing the bucket.
