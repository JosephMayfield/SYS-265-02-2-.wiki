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

<img width="612" height="116" alt="image" src="https://github.com/user-attachments/assets/23b088b9-2000-4d43-866d-6dbf84ccdb93" />

**Deliverable 1. Screenshot showing only your Powershell commands & output on AD01 via MGMT01:**

Create Software Deploy OU:

`New-ADOrganizationalUnit -Name "Software Deploy"`

<img width="832" height="70" alt="image" src="https://github.com/user-attachments/assets/765e12a5-c14e-4305-8a57-b7c5488906fe" />

Move Objects into New OU:

`Move-ADObject -Identity "CN=wks01-joseph,CN=Computers,DC=joseph,DC=local” -TargetPath "OU=Software Deploy,DC=joseph,DC=local"`

`Move-ADObject -Identity "CN=Joseph Mayfield,CN=Users,DC=joseph,DC=local" -TargetPath "OU=Software Deploy,DC=joseph,DC=local"`

Delete Test OU

`Get-ADOrganizationalUnit -Identity "OU=Test OU,DC=joseph,DC=local" |`
`Set-ADObject -ProtectedFromAccidentalDeletion:$false -PassThru |`
`Remove-ADOrganizationalUnit -Confirm:$false`

<img width="1262" height="205" alt="image" src="https://github.com/user-attachments/assets/a5189a17-7894-4e2d-9d3c-a9535f13110e" />

## Deploying Software via GPO

One popular GPO feature is deploying software across an AD domain.

On MGMT01, download the current Putty x64-bit Windows Installer Package.

Next, create a Share on MGMT01 named ‘Software’ and place Putty’s .msi in it, so users and computers (via GPO) can access & install it shortly.

Creating OU Share:

<img width="781" height="554" alt="image" src="https://github.com/user-attachments/assets/f8bdce93-eb68-49b8-8874-61ffb988110c" />

<img width="761" height="557" alt="image" src="https://github.com/user-attachments/assets/a7148395-6ff0-4182-b7ef-2ec9527b8a23" />

**Deliverable 2. Screenshot showing WKS01 under regular named account, doing a quick test of the new Share on MGMT under your regular named account on WKS01 displaying regular account, hostname & share with Putty’s .msi in it, as below:**

<img width="1041" height="483" alt="image" src="https://github.com/user-attachments/assets/49b9a4a6-c0bd-47b7-8a89-935b04d8c34e" />

# Create new GPO named "Deploy SW"

**Install Group Policy Management on mgmt01-joseph via features**

<img width="781" height="553" alt="image" src="https://github.com/user-attachments/assets/8ec6ba07-40d3-47f3-a74d-ccabdf06176f" />

**Create a new GPO named Deploy SW within the Software Deploy OU**

<img width="752" height="526" alt="image" src="https://github.com/user-attachments/assets/0bfce864-edd2-47b6-aaf8-3be667b470d3" />

Edit the new GPO by creating a new Software installation, and assign Putty’s .msi package to deploy.

<img width="789" height="577" alt="image" src="https://github.com/user-attachments/assets/316b2c49-2944-4b10-bcfb-f7484cfce080" />

With the new GPO setting

 * run `gpupdate /force` on WKS01
 * allow the restart when prompted


<img width="766" height="458" alt="image" src="https://github.com/user-attachments/assets/4931f0d6-4433-481e-bccd-06c412290715" />


**Deliverable 3: One screenshot of Event Viewer using the GUI displaying the only single System information event log from the source Application Management Group Policy which validates “The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded” on WKS01.**

<img width="1288" height="790" alt="image" src="https://github.com/user-attachments/assets/21c6ffe4-dd18-474d-8066-f2851018b723" />

**One screenshot of Powershell displaying the only single System information event log from source Application Management Group Policy which validates “The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded” on WKS01.**

`Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Application Management Group Policy'; Id=302} | Sort-Object TimeCreated -Descending | Select-Object -First 1 TimeCreated, Id, LevelDisplayName, Message`

<img width="1264" height="189" alt="image" src="https://github.com/user-attachments/assets/992c444c-6b6d-422d-853a-92d015980196" />






