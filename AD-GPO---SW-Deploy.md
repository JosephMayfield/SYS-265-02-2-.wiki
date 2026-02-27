## Objectives: 
* Setup GPO
* * Deploy Application 

**Prepare an OU, user & workstation**

Before we get into configuring a Group Policy Object (GPO) within Active Directory (AD), let’s set the AD stage to deploy a software package. Via AD Users & Computers, create a “Test OU”

<img width="754" height="525" alt="image" src="https://github.com/user-attachments/assets/50cddd72-8642-4868-95f4-526f2f7aaab8" />

**How it should look:**

<img width="751" height="529" alt="image" src="https://github.com/user-attachments/assets/1f2116a6-49bd-45a4-a935-a2d880186818" />

For this task, use **PowerShell** from **MGMT01** to remotely manage **AD01** and perform the following Active Directory actions:

Create a new Organizational Unit (OU) named “**Software Deploy**.”

Move the **WKS01 computer object** and your standard named user account into this new OU.

Delete the previously created “**Test OU**.”

**Deliverable 1. Screenshot showing only your Powershell commands & output on AD01 via MGMT01:**





