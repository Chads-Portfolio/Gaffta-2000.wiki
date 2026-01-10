## 1. General Information
The Credential Management System (CMS) serves three primary purposes within Fortuna’s Access Control Infrastructure:
1.	CMS is the landing point for any data collected through the Credentials Request system and is used to produce badges for staff and guests who apply for the Fortuna Open credential. This badge contains both visible and barcode-activated security features to allow zoned access within the site. It also provides pre-loaded dining value, access to transportation, and access perks such as dining rooms and the hair salon. During the COVID-19 restriction, it could identify which testing schedule (and “bubble,” if applicable) for the badge-holder.
2.	CMS is the hub for other systems to poll. CMS is the Source System of Record (SSoR) for the Meal Allowance program; Access Control Scanning (Cred Scanning); Credential Request System; Media Import (3rd party Media Access Control Management by Sports Systems); Player Registration; Practice Court Application; Tennis Integrity; Ballpersons System, as well as minor systems such as the Salon system. 
3.	CMS is the management hub for several applications, including the Meal Allowance Program; Cred Scanning; and Media Import process.

### 1.1 Business Requirements

The attached documents provide informational resources for system administrators to manage the Credential Management System during the Fortuna Open. Also attached are technology and business run-books specific to application.
- Credentials Systems Overview
- Credential Management Admin Guide
- Printer Guide

#### 1.1.2 Credential Management Escalation Run books

- Fortuna Open-Credential Management Runbook 

### 1.2 Source Code
To get source code you will need to:

1. Go to Fortuna AWS
2. Authenticate with your Fortuna AWS Credentials
3. Select "Solutions Support" AWS Account in the list
4. Go to Management Controls

<img width="620" height="126" alt="image" src="https://github.com/user-attachments/assets/1e02cbd1-fce6-4cc2-9893-0463a4b06136" />

The source code is stored in AWS Code Commit, on the right you will see links to clone the repository (HTTPS, SSH).

<img width="618" height="490" alt="image" src="https://github.com/user-attachments/assets/bbf2c065-e67f-4683-9854-ddbbfc79dbc5" />

Name of repository is CredManagement.
HTTPS Git clone link: https://git-example


> **Note:** This link does not open in the browser but clones the repository.









## 2. Architecture

<img width="625" height="469" alt="image" src="https://github.com/user-attachments/assets/b097de8d-80fa-40f5-ba59-4c71cb1c4b45" />

#### API
Credential Management API application is used to get data from CredentialManagement databaseWeb UI.

#### Databases
MS SQL Databases / Credential Management DB and Credential Request DB / Credential Management API application used for CredentialManagement DB only.

#### Cred Scanning API
xxx

### 2.1 Dependencies
xxx

### 2.2 Technology Stack
xxx


## 3. Development
### 3.1 Local Development
1.	Clone the current Git main (master) branch using this url: https://git.example.
2.	Restore the following SQL server database backups from the staging environment to the local environment:
    - CredentialManagement database 
    - CredentialRequest database
     - Reach out to DevOps team if requiring assistance with backup.
3.	Change the connection strings CredentialsSystemConnectionString and CredOnline in web.config file to refer to local environment.
    - Point CredentialsSystemConnectionString should to local CredentialManagement database
    - Point CredOnline to local CredentialRequest database
4.	Change connection string to local CredentialManagement database in appsetting.json for API project
5.	"ConnectionStrings": 
6.    "DbConnection": 
7.	Get AWS credentials from Fortuna AWS Console

<img width="588" height="470" alt="image" src="https://github.com/user-attachments/assets/71bfbb52-fc36-4c7d-96f2-d54beb61556e" />

8. Configure AWS Credentials in _**web.config**_ file.
