Risk-assessment


REG NO: 212225230215


ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS


Objective
To identify storage assets in AWS S3, identify possible vulnerabilities and threats, and assess their likelihood, impact, and risk level.

1. Software / Cloud Services Required
AWS Account
Web Browser
Internet Connection
Cloud Services Used
Cloud Platform	Storage Service
AWS	Amazon S3
PART A — AWS S3 STORAGE ASSESSMENT
Step 1: Login to AWS
Open the AWS Management Console.
Sign in using your AWS account.
Search for S3.
Select Amazon S3.
Step 2: Select the S3 Bucket
Click Buckets.

Select the S3 bucket created in the previous experiment.

Record:

Bucket name
AWS Region
Number/type of objects
S3 Bucket Overview
<img width="1764" height="796" alt="image" src="https://github.com/user-attachments/assets/d881201e-62f7-4703-bf99-96a246da7d2d" />



Step 3: Check Block Public Access
Open the S3 bucket.
Select Permissions.
Locate Block public access (bucket settings).
Check Block all public access.
Record
ON → Secure configuration
OFF → Potential public-access risk
Screenshot: Block Public Access Settings

<img width="1671" height="789" alt="image" src="https://github.com/user-attachments/assets/c347a84a-beab-43a9-a1d9-2d6360ab7a2f" />




Step 4: Check Bucket Versioning
Select the Properties tab.

Locate Bucket Versioning.

Record whether it is:

Enabled
Disabled
Security Purpose
Versioning helps recover previous versions of objects after accidental deletion or modification.

Screenshot: Bucket Versioning

<img width="1659" height="805" alt="image" src="https://github.com/user-attachments/assets/d4ec0556-d1e9-41b6-869e-b22751c3b117" />



Step 5: Check Default Encryption
Stay in the Properties tab.
Locate Default encryption.
Record the encryption type.
Possible configurations include:

SSE-S3
SSE-KMS
DSSE-KMS
Security Purpose
Encryption protects stored data from unauthorized disclosure.

Screenshot: Default Encryption

<img width="1231" height="588" alt="image" src="https://github.com/user-attachments/assets/461d4c99-78bb-4904-849b-83c140a2c898" />



Step 6: Check Bucket Policy
Select Permissions.
Locate Bucket policy.
Check whether a bucket policy exists.
Record:

Policy exists
No policy
Note: A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.

Screenshot: Bucket Policy Section

<img width="1495" height="757" alt="image" src="https://github.com/user-attachments/assets/a18a8593-c330-4521-978c-0e6dc7709601" />



Step 7: Check Object Ownership and ACL
In Permissions, locate Object Ownership.
Record the current configuration.
A common secure configuration is:

Bucket owner enforced

This means:

ACLs are disabled.
Objects are owned by the bucket owner.
Access is controlled using policies.
Screenshot: Object Ownership

<img width="1486" height="765" alt="image" src="https://github.com/user-attachments/assets/72b43301-ad59-48da-8249-300f2666447b" />

Step 8: Check Server Access Logging
Go to Properties.

Locate Server access logging.

Record whether it is:

Enabled
Disabled
Security Purpose
Logging helps investigate suspicious or unauthorized access to the bucket.

Screenshot: Server Access Logging
<img width="1492" height="766" alt="image" src="https://github.com/user-attachments/assets/ce489718-acc5-4634-aaad-fc162d70d55b" />

## PART B — AWS RISK ASSESSMENT

After checking the S3 configuration, identify possible vulnerabilities and threats.

### Risk Formula

**Risk Score = Likelihood × Impact**

### Likelihood Scale

| Score | Description |
|---|---|
| 1 | Very Low |
| 2 | Low |
| 3 | Medium |
| 4 | High |
| 5 | Very High |

### AWS Risk Assessment

| Asset | Vulnerability | Threat | Likelihood | Impact | Risk Score | Risk Level | Recommended Mitigation |
|---|---|---|---|---|---|---|---|
| S3 Bucket | Versioning disabled | Accidental/malicious data deletion | 3 | 4 | 12 | High | Enable versioning |
| S3 Bucket | Access logging disabled | Difficult investigation of unauthorized activity | 3 | 3 | 9 | Medium | Enable appropriate logging |
| S3 Bucket | Public access enabled | Unauthorized data access | 4 | 5 | 20 | Critical | Enable Block Public Access |
| S3 Bucket | Weak access permissions | Unauthorized modification/access | 3 | 4 | 12 | High | Apply least privilege |

<img width="1032" height="542" alt="image" src="https://github.com/user-attachments/assets/ad657f27-6be6-4a00-8d69-3919d2eaf799" />


## PART C — FINAL RISK SUMMARY

Students should summarize the identified risks.

| Cloud | Asset | Major Risk | Risk Level | Mitigation |
|---|---|---|---|---|
| AWS | S3 Bucket | Versioning disabled | High | Enable versioning |
| AWS | S3 Bucket | Logging disabled | Medium | Enable appropriate logging |

## RESULT

The storage assets in **AWS S3** are identified and analyzed. Various security configurations, vulnerabilities, threats, likelihood, and impacts were evaluated. Risk scores were calculated using the **Likelihood × Impact** method, and appropriate security mitigation measures were recommended.



