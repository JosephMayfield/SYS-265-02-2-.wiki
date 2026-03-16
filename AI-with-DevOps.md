# AI with DevOps

## PREP

**Check to make sure this still works**

**ansible windows -i inventory.txt -m win_ping**

several configuration steps were required to allow Ansible to communicate with the Windows hosts using WinRM.

## Step 1 — Configure the inventory file

First, I edited the Ansible inventory file to correctly define the Windows hosts and credentials.

`nano inventory.txt`

The Windows hosts were added to the [windows] group, and login credentials were specified.

**Example:**

<img width="859" height="270" alt="image" src="https://github.com/user-attachments/assets/a216d3c5-a19c-452b-8bc2-891e7f31a0cd" />

This allowed Ansible to know how to connect to the Windows machines.

## Step 2 — Enable WinRM on Windows hosts

On both MGMT01 and WKS01, PowerShell was opened as Administrator and WinRM was enabled.

`winrm quickconfig -force`

`Enable-PSRemoting -Force`

`Set-NetFirewallRule -Name WINRM-HTTP-In-TCP -Enabled True`

`Restart-Service WinRM`

This allowed remote management connections from the Ansible controller.

## Step 3 — Verify correct login account

The command below was used on WKS01 to determine the correct domain account format.

`whoami`

Output showed:

`joseph\joseph.mayfield-adm`

This confirmed that the domain account had to be used instead of the local Administrator account.

The inventory file was updated to use the correct username format with a double backslash.

`ansible_user=joseph\\joseph.mayfield-adm`

## Step 4 — Test connectivity with win_ping

After correcting the inventory file and enabling WinRM, the following command was used to test connectivity.

`ansible windows -i inventory.txt -m win_ping.`

Successful output:

**mgmt01-joseph | SUCCESS**
**wks01-joseph | SUCCESS**

Step 5 — Result


***


After completing these steps, Ansible was able to communicate with the Windows machines, allowing playbooks to be executed for system administration, system hardening, and AD DS configuration tasks.

We are currently at the assignment stage where you need to create and run the playbook with the 6 selected elements. I’ll restate the steps cleanly without emojis.

## Step 1 — Confirm the six elements being used

**System Administration**

* Install nginx on Ansible01

* Create folder C:\Scripts on MGMT01

**System Hardening**

* Disable root SSH login on Ansible01
* Enable Windows Firewall on WKS01

**AD DS / GPO Hardening**

* Set minimum password length to 12
* Disable Guest account

**These meet the assignment requirement of 2 + 2 + 2.**

## Step 2 — Verify inventory file

Open the inventory file:

`nano inventory.txt`

Make sure it looks like this:

<img width="834" height="276" alt="image" src="https://github.com/user-attachments/assets/6333078d-1b8a-4ce6-8b3d-1ddbe66f9cd9" />

Save and exit.

## Step 3 — Create the playbook

`cd ~/ansible`

`nano springbreak.yml`

<img width="1537" height="868" alt="image" src="https://github.com/user-attachments/assets/b3399175-114f-489e-87bc-8a0426920d15" />

<img width="399" height="25" alt="image" src="https://github.com/user-attachments/assets/ad55a7d6-3c99-4bad-8106-e6afd65da8ac" />






