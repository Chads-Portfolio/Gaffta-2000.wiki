| Procedure Name | Communication Monitoring Procedure |
| :--------------- | ----------------------------- |
| Procedure Number | xxx |
| Procedure Contact | xxx |
| Responsible Dept | xxx |
| Related Policy | xxx |
| Effective Date | xxx | 

## 1 Overview
### 1.1 Introduction 

JQP uses the Communication Engine technologies to generate outgoing communications sent to JQP 
Members—JQP uses the vendor Twilio to manages SMS messages sent to Members. These 
pension related communications are daily generated and sent to Members for a variety of reasons. 
Sometimes the Communication Engine and Twilio fail to generate and/or send the communications 
to the Members this requires IT Operations to monitor and open a Service Now ticket when this 
occurs. The Service Now tickets are reviewed by the Production Support Team who also determines 
the resolution for each Service Now ticket opened by IT Operations for the communications failures. 
If the Production Support Team determine that the communications failures include Member-facing 
communications, they email the Office of Operations Help Desk—carbon copying the 
Director of Office of Operations. Office of Operations coordinates the Member-facing 
communications and resolution efforts.  

### 1.2 Purpose
The purpose of this document is to provide IT Operations a procedural guide to monitor and 
manage the failed outgoing communications intended for JQP Members. The document includes the 
following sections: Frequency, Definitions, Roles & Responsibilities, Procedure, and an Appendix.

### 1.3 Frequency
IT Ops will monitor the status of outgoing communications at 8 am and 4 pm each business day. 

### 1.4 Key Peformance Indicators
Monitoring for communication failures is completed every business day at 8 am and 4 pm 
Service Now tickets are opened within the same business day. 

### 1.5 Definitions
| Term | Definition |
| ------- | --------- |
| SMS | Short Message Service |
| Twilio | The Vendor which JQP uses to process SMS messages for Members. |
| Communication Engine | The catchall term used by JQP to define the technologies used in the generation of printed letter/email/receipt for Members.|

## 2 Roles and Responsibilities
| Role | Unit | Responsibility |
| ----- | ----- | ---------- |
| IT Ops Associate | IT Operations | To monitor communication engine, SMS, and call failures. Open Service Now ticket (Get Help> Report ASPEN issue).|
| Production Support Associate | IT Enterprise Applications | To resolve technical issues related to failures in the generation, printing and sending of outgoing communications. Notifying by email the OOHD for member-facing issues. |
| Office of Operations Help Desk | Office of Operations | To manage member-facing issues associated with communication engine failures. |

## 3 Overview of Steps

1. Communication Tracking

## 4 Procedure 

The following procedures provide steps to monitor and manage issues related to failures 
associated with the generation, printing and delivering of the following TRS outgoing 
communications: Standard Mail, Email, SMS and Calls (Voice). 

### 4.1 Communication Tracking

The Communication Tracking Lookup screen displays the statuses of the outbound 
communications which JQP sends to Members. The Communication Engine generates and prints 
or sends communications to Members via standard mail and email. When the Communication 
Engine fails to generate or send an outgoing communication, this is indicated on the  
Communication Tracking Lookup screen, and requires an IT Operations Associate to open a 
Service Now ticket. This process requires an operator to monitor communication failures at 8 am 
and 4 pm each business day. They will monitor the **Failed** and **Pending** communications.  

- Log onto APSEN 8 am and 4 pm
- Click **Communication**>**Communication Tracking Lookup** in the task bar. The **Communication 
Tracking Lookup** screen is next. 

<img width="675" height="347" alt="image" src="https://github.com/user-attachments/assets/b90b7b9c-8601-40e1-959a-4d78a7e5e9f8" />

- Click the Calendar Icon in the <u>Date Generated (From)</u> box—*select the previous business day*.  
- Click the Calendar Icon in the <u>Date Generated (To)</u> box-*select the current business day*.
- Note: It is important to enter the current business day in the <u>Date Generated (To)</u> because it excludes the current business day’s communications.
- Click <u>Outgoing Status Group</u> dropdown, select **Failed** and click Search to trigger the Search Results. Note: Repeat step to view the **Pending** status. 

<img width="675" height="347" alt="image" src="https://github.com/user-attachments/assets/707acc20-5a48-4831-b5a7-15c5c5d87d69" />

- Note: The user can Drag and drop columns onto the filter to arrange the communications by their status.
- Open a Service Now ticket when status reads **Failed**, and indicate the **Failed** status in the 
Service Now ticket.
- Open a Service Now ticket for the **Pending** <u>only after the 4 pm check.</u> Note: Sometimes the Communication Engine requires more time to process the outgoing communications. 

