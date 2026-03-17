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

## Step 5 — Result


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

**Deliverable 01 — Playbook**

[springbreak.yml file](https://github.com/JosephMayfield/SYS-265-02-2-/blob/main/springbreak.yml)

or type it by doing so below:

`nano springbreak.yml`

<img width="804" height="618" alt="image" src="https://github.com/user-attachments/assets/65eb77ea-693a-4212-942a-75d39da708fb" />

<img width="521" height="418" alt="image" src="https://github.com/user-attachments/assets/b4a3fa2e-7d90-4a90-93f2-b3f120ef8b06" />

**Save with**

**Ctrl+X**

**Y**

**Enter**

## Step 4 — Run in check mode (required by your prompt)

ansible-playbook springbreak.yml -i inventory.txt --check

<img width="1058" height="764" alt="image" src="https://github.com/user-attachments/assets/fb11aef2-2624-42f3-b19b-7be627cd98d0" />

## Step 5 — Run normally

<img width="918" height="98" alt="image" src="https://github.com/user-attachments/assets/7760339b-5f83-4df2-b797-b1edc384c5c6" />

`ansible-playbook springbreak.yml -i inventory.txt`

## Deliverable 01 In the same Google Doc and similar to previous assignments, please include screenshots with brief descriptions related to the successfully executed 6 elements.

<img width="918" height="98" alt="image" src="https://github.com/user-attachments/assets/7760339b-5f83-4df2-b797-b1edc384c5c6" />

**Deliverable 2 nginx installed on **Ansible01****

**ssh deployer@ansible01-joseph**

`rpm -q nginx`

<img width="383" height="64" alt="image" src="https://github.com/user-attachments/assets/3ee168a9-27a1-4165-8814-114c2ed78f76" />

**Deliverable 3 vim installed on Ansible02**

**ssh deployer@ansible02-joseph**

`rpm -q vim-enahcned`

<img width="431" height="58" alt="image" src="https://github.com/user-attachments/assets/29246ffa-75ef-4fd5-9a9e-120e7904a51a" />

**Deliverable 4 SSH root disabled on Ansible01**

`sudo grep PermitRootLogin /etc/ssh/sshd_config`

<img width="612" height="62" alt="image" src="https://github.com/user-attachments/assets/ab86924a-fb06-4c63-927d-81b1e3ae9b9a" />

**Deliverable 5 Scripts folder on MGMT01**

<img width="928" height="372" alt="image" src="https://github.com/user-attachments/assets/a6c395e9-89e6-413e-878b-e7744cb2a6f4" />

**Deliverable 6 Password length policy**

Run on **MGMT01:**

secpol.msc

Account Policies → Password Policy

<img width="807" height="754" alt="image" src="https://github.com/user-attachments/assets/7064a34d-6246-4f45-a139-03159c9135ae" />

**Deliverable 7 Guest disabled**

`lusrmgr.msc`

Users → Guest → disabled

<img width="1277" height="906" alt="image" src="https://github.com/user-attachments/assets/5e7f89e8-8afc-4a1c-b938-9d96e19d744c" />
























