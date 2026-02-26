# Automation with Ansible

## Lab Setup:

**controller (ubuntu)**

**Networking Setup**

LAN Network Card:

<img width="397" height="207" alt="{BB5EBCB9-C2CB-4470-8AD1-C461F1C93E46}" src="https://github.com/user-attachments/assets/6903bff7-4d78-4f01-a5e1-18f43c381ed0" />

Netplan Config:

`cd /etc/netplan`

`sudo vim 00-installer-config.yaml`

<img width="261" height="214" alt="{B6D818F8-BB14-41D2-A409-91A5233E3347}" src="https://github.com/user-attachments/assets/d1dea8e3-0d34-410d-ad57-f0366f39da50" />

`sudo netplan apply`

`ip a`

`ip route show`

**Account Creation:**

`adduser joseph-loc`

`adduser deployer`

`usermod -aG sudo joseph-loc`
`usermod -aG sudo deployer`

Hostname Config:

`sudo vim /etc/hostnme`

<img width="138" height="43" alt="image" src="https://github.com/user-attachments/assets/205a2281-0f77-433e-815c-8be9944a2aed" />

`sudo vim /etc/hosts`

<img width="394" height="144" alt="image" src="https://github.com/user-attachments/assets/f85e14df-9b95-4704-9356-a2e55dd3fea8" />

`sudo vim /etc/cloud/cloud.cfg`

<img width="492" height="51" alt="image" src="https://github.com/user-attachments/assets/ebe90bf1-7948-4074-a9b0-6feedbb40b79" />

`sudo systemctl reboot`

<img width="329" height="61" alt="{7E4ED584-BB84-4356-ABBB-7A357180F089}" src="https://github.com/user-attachments/assets/502cd0b6-1740-4cbb-8b0a-85da0cb446d5" />

## ansible01 (centos)

Networking Config LAN Network Card:

<img width="400" height="203" alt="{C7B18883-C214-43E7-8FCC-FFBB5139D5B3}" src="https://github.com/user-attachments/assets/59b0d06b-8be7-4ad8-a690-5e0d2f83601f" />

nmtui config:

<img width="579" height="498" alt="{AAAEA755-505F-4973-A3BC-D3BCFBC68430}" src="https://github.com/user-attachments/assets/90c68afd-d4e3-4110-83db-4c61b5cf42e1" />

Hostname Setup

nmtui:

<img width="413" height="117" alt="{CF513E90-92BF-413E-A357-450DF6695AD5}" src="https://github.com/user-attachments/assets/d2849a69-0f64-4a76-bb77-0549bb6ebc57" />

confirmation:

<img width="267" height="72" alt="{BC9AFA15-3210-4339-92D4-33594D18B12B}" src="https://github.com/user-attachments/assets/1d8c8d05-9d9d-4ea8-9ae4-5bd2a4d73660" />

**Account Creation**

`useradd deployer`

`usermod -aG wheel deployer`

`passwd deployer`

## ansible02 (rocky)

**same as ansible except for the IP and Hostname**

**Deliverable 1. A screenshot similar to the one below showing an SSH session from mgmt01 to controller and within that session a DNS lookup for controller against ad01, pinging ansible1, ansible2 and champlain.edu**

<img width="763" height="473" alt="{1E60B223-050D-42DC-B66A-4FA74540EA4C}" src="https://github.com/user-attachments/assets/7c3bd1ef-33b3-4c37-9548-c12549f4249c" />

**Deliverable 2. Within your ssh login as a named sudo user, use sudo su - deployer to switch to the deployer user. Provide a screenshot similar to the one below.**

<img width="577" height="144" alt="image" src="https://github.com/user-attachments/assets/37f0fb5f-92b3-4bdb-a598-9856c0b1123d" />

## Installing Ansible

`sudo apt install ansible sshpass python3-paramiko`

**Deliverable 3. Provide a screenshot similar to the one below, indicating a successful ansible installation:**

`ansible --version`

<img width="866" height="180" alt="image" src="https://github.com/user-attachments/assets/1db29164-05fc-4f2f-91fb-9b2f2b66c4ee" />

## SSH Keys

create sudoers file on all 3 boxes: (I used NANO against my will VIM SUPREMACY)

**I had to install vim on rocky**

`vim /etc/sudoers.d/sys265`

<img width="481" height="60" alt="image" src="https://github.com/user-attachments/assets/06242f52-78ba-4dc1-ac5f-0a718307e254" />

As the deployer user on controller, create an RSA keypair with a passphrase protected private key and using ssh-copy-id, add deployer@controller's public key to the deployer accounts on ansible1 and ansible2.

`ssh-keygen -t rsa -b 4096`

<img width="655" height="356" alt="image" src="https://github.com/user-attachments/assets/408855df-bec6-417c-bae6-9acbd29137b1" />

### KeyGen

`eval $(ssh-agent)`

<img width="442" height="41" alt="image" src="https://github.com/user-attachments/assets/b884ce06-4300-433b-b7a8-abab3cecc066" />

### ssh-copy-id:

`ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@10.0.5.91`

`ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@10.0.5.92`

Successful SSH without password:

<img width="674" height="165" alt="image" src="https://github.com/user-attachments/assets/f2d92954-1ed0-404a-8286-10153ae8e49d" />

**Deliverable 4. Demonstrate passwordless ssh with rsa authentication to both ansible1 and ansible2 from the controller. Provide a screenshot similar to the one below that shows passwordless authentication and then passwordless elevation to root on each system.**

<img width="694" height="407" alt="image" src="https://github.com/user-attachments/assets/507f9951-c85e-4bff-8fe2-3e4f5f354b20" />

## First run

Setup the following directory hierarchy and inventory file on controller-yourname. The assumption is that ansible1-yourname and ansible2-yourname resolve via DNS. Run the first ansible ping.

I ran into issues echoing into inventory.txt so I sudo -i into root and then ran it again while writing the absolute path since I was now a different user

`pwd` (should return /home/deployer)

`mkdir -p ansible/roles`

`cd ansible/`

`echo ansible01-joseph>> inventory.txt`

`echo ansible02-joseph>> inventory.txt`

`cat inventory.txt` (Quality Assurance)

`ansible all -m ping -i inventory.txt`

<img width="622" height="22" alt="image" src="https://github.com/user-attachments/assets/884c0268-8593-4655-a135-8a9a9f88659c" />

<img width="498" height="246" alt="image" src="https://github.com/user-attachments/assets/43e7e610-0e3c-4174-9333-5669a4c4dc61" />

Try a few ad-hoc operating system commands similar to the use of id below

<img width="593" height="17" alt="image" src="https://github.com/user-attachments/assets/31083f34-0ee9-4643-9bc8-d76b049b6618" />

<img width="937" height="118" alt="image" src="https://github.com/user-attachments/assets/d253bbc3-4d89-4bb0-b4ce-27beb0f09650" />

Deliverable 5. Provide a screenshot of one of your executed commands (not id)

<img width="938" height="197" alt="image" src="https://github.com/user-attachments/assets/0ffb913c-4340-476c-8fa5-855492616e64" />

(IGNORE THE TEXT IN RED. I FORGOT TO ADD ANSIBLE01 AND PUT ANSIBLE WHEN DOING THE ECHO COMMANDS.)

Update your inventory to categorize your ansible2 host by type. Then test ping against just the hosts under the [webmin] tag

`nano inventory.txt`

<img width="567" height="116" alt="image" src="https://github.com/user-attachments/assets/8ebe13b3-7115-4281-9c2a-4b3bb00ea775" />

`ansible webmin -m ping -i inventory.txt`

<img width="687" height="148" alt="image" src="https://github.com/user-attachments/assets/01aa35f4-9ba6-4a41-b544-e66ca66b8424" />

## webmin playbook installation

`ansible-galaxy install semuadmin.webmin -p roles/`

<img width="839" height="98" alt="image" src="https://github.com/user-attachments/assets/d0905dc0-2241-437c-b2e5-56c1e1a2bf30" />

**In the event that Ansible Galaxy cannot be used, implement an alternative solution or build custom roles as needed.**

I created a file named .webmin.yml inside the /ansible/roles directory.

<img width="420" height="703" alt="image" src="https://github.com/user-attachments/assets/f879d495-393b-4c05-823c-08a22757149c" />

Save and exit

Then back out of the roles directory with this command

`Cd ..`

You should now be in the ‘/ansible’ directory and not ‘/ansible/roles’

**Run the play book!**

<img width="752" height="30" alt="image" src="https://github.com/user-attachments/assets/50dc96f3-1e33-456c-a39b-391a50d6fbb8" />

What you will see: 

<img width="1261" height="264" alt="image" src="https://github.com/user-attachments/assets/96bcc099-120c-45c0-8a0c-7a1d4d04f297" />

This will take a couple minutes, go grab some popcorn

<img width="1262" height="173" alt="image" src="https://github.com/user-attachments/assets/9c596ac2-3937-4771-9baf-b149e3551b6f" />


`ls roles/`

<img width="418" height="55" alt="image" src="https://github.com/user-attachments/assets/abd9c645-4691-440c-9859-5b0a92e6cf35" />

**Login to webmin as root@ansible02-joseph**

Then on mgmt open a brower and here is what I typed:

ansible02-joseph.joseph.local:10000

<img width="946" height="562" alt="image" src="https://github.com/user-attachments/assets/79a7441b-7bc7-4a79-98a1-c80cd54dd57a" />

Click advance, then continue

**Log in with root and your root's password**

**Deliverable 6.  Provide a screenshot that shows some aspect of Webmin's logged-in interface like the one shown below:**

<img width="1278" height="758" alt="image" src="https://github.com/user-attachments/assets/dde98412-c1c1-4888-a826-1e05e234a6a7" />

## Ansible Galaxy

Head over to galaxy.ansible.com and spend some time looking for roles that are built for CentOS, Redhat or EL version 7.

<img width="831" height="402" alt="image" src="https://github.com/user-attachments/assets/f0dfafe2-2424-49ae-980f-5e9f8dad5a2f" />

**Deliverable 7: Deploy a different role to ansible1. Provide a screenshot of your successful playbook execution**

First, we're going to put Ansible into its own category in the **inventory.txt** file

**cd ansible**

Next

**sudo nano inventory.txt**

<img width="740" height="180" alt="image" src="https://github.com/user-attachments/assets/f21e5ae4-0870-4c11-b6fc-d4b32521eb51" />

**CTRL + X**

**Y**

**ENTER**

Then

<img width="658" height="147" alt="image" src="https://github.com/user-attachments/assets/1cf2a54a-5801-4869-9632-b239dcbd3d2d" />

Create a New Role (Different From Webmin)

`ansible-galaxy init roles/httpd`

<img width="582" height="34" alt="image" src="https://github.com/user-attachments/assets/e1d56eed-5273-4de6-ab0a-1552e338e0a0" />

Edit the Role Tasks

`nano roles/httpd/tasks/main.yml`

<img width="795" height="148" alt="image" src="https://github.com/user-attachments/assets/caafc2a7-fe0a-4307-9b20-135443686d20" />

Delete everything inside and paste:

<img width="437" height="340" alt="image" src="https://github.com/user-attachments/assets/6e5a9f43-bbd0-4798-b93b-a283d9dd2cd4" />

Save and exit.

Create the Playbook

`nano deploy-httpd.yml`

<img width="137" height="83" alt="image" src="https://github.com/user-attachments/assets/00671f2e-e043-4e91-8965-df4b91f0ec78" />

Save and exit.

Run It

`clear`

Then run:

`ansible-playbook -i inventory.txt deploy-httpd.yml`

<img width="803" height="132" alt="image" src="https://github.com/user-attachments/assets/cee5d36c-9124-4ba9-862e-d18e817a572a" />

Progress: 

<img width="1258" height="189" alt="image" src="https://github.com/user-attachments/assets/c6976546-4767-4130-9bdd-4ca01412511c" />

**Deliverable 7: Deploy a different role to ansible1. Provide a screenshot of your successful playbook execution**

You want to see: 

<img width="1257" height="98" alt="image" src="https://github.com/user-attachments/assets/212a6f25-b00b-47a9-bd40-307f10d26874" />

**Deliverable 8: Provide a screenshot of your new service functionality from a remote client perspective.**

Had to install git:

`sudo yum install git -y`

or

`sudo yum install git`

<img width="387" height="92" alt="image" src="https://github.com/user-attachments/assets/a4e08b95-4090-43af-bb60-6ecee7c67605" />

## Windows Automation

In Systems Administration 1, we learned the fundamentals of Linux automation using Ansible. Now, we will expand on that knowledge by exploring how the same automation framework can be applied to Windows administration.

## Preparing MGMT01 for Ansible configuration.

The lab guide is outdated, download from here:

https://github.com/PowerShell/Win32-OpenSSH/releases

<img width="857" height="43" alt="image" src="https://github.com/user-attachments/assets/d663c784-0228-4453-9ef1-f8cc9c0c64dc" />

Go to powershell and run this while being in the downloads directory

<img width="812" height="248" alt="image" src="https://github.com/user-attachments/assets/dc256a45-e006-4890-b8f2-78585b401efe" />

Set Startup to Automatic:

`&sc.exe config sshd start= auto`

`&sc.exe config ssh-agent start= auto`

<img width="666" height="71" alt="image" src="https://github.com/user-attachments/assets/6907739d-0ec4-418a-9d5f-d1d4b7392186" />

start ssh:

<img width="571" height="178" alt="image" src="https://github.com/user-attachments/assets/89c6c1c0-2ca7-43ed-8fc4-05b23b77a481" />

I already have it running it should be fine if its already running for you too

Open Port 22:

`netsh advfirewall firewall add rule name="Open Port 22" dir=in action=allow protocol=TCP localport=22`

<img width="961" height="61" alt="image" src="https://github.com/user-attachments/assets/6f2ea4db-202b-4630-8582-dc5c286e8f23" />

## Set Powershell to be the Default Shell for SSH

**Deliverable 9. Provide a screenshot that shows a successful ssh login to a powershell prompt from controller to mgmt01 similar to the one below.**

<img width="1601" height="589" alt="image" src="https://github.com/user-attachments/assets/6fe9ae6b-a261-4a8b-86b8-9c3686e2f1b8" />

Update your inventory file to add a new group called windows with mgmt01-yourname as the host in that group. Also include the variables associated with that group [windows:vars].

**cd into ansible on deployer@controller01-yourname:**

<img width="508" height="82" alt="image" src="https://github.com/user-attachments/assets/273ce549-0a36-40a3-a6a2-69865df876a8" />

Then:

<img width="249" height="99" alt="image" src="https://github.com/user-attachments/assets/c8df070f-f1f4-4d33-885d-9d7b7d2ba31f" />

It should fully look like this:

<img width="460" height="322" alt="image" src="https://github.com/user-attachments/assets/61bd6588-6785-4454-9635-6972756ad1a7" />

Test webmin only:

`ansible webmin -m ping -i inventory.txt`

<img width="660" height="170" alt="image" src="https://github.com/user-attachments/assets/96452626-e6cf-4757-8f27-6f7addff023f" />

test windows only:

ansible windows -i inventory.txt -m win_ping

<img width="719" height="84" alt="image" src="https://github.com/user-attachments/assets/4f014e70-4d92-4997-b7ef-713684be81c9" />

`cat inventory.txt`

<img width="563" height="337" alt="image" src="https://github.com/user-attachments/assets/1de2a330-b62c-4c92-b6aa-5456dd8e7e09" />

Deliverable 10. Provide a screenshot similar to the one below that shows a successful win_ping from controller to mgmt01.

<img width="692" height="81" alt="image" src="https://github.com/user-attachments/assets/57637bb2-d438-4d89-80d0-69c4d35c53a6" />

# Go to wks01

go to powershell and run:

``winrm quickconfig -force``

The run: 

``Enable-PSRemoting -Force``

Allow Basic + NTLM Authentication

``Set-Item -Path WSMan:\localhost\Service\Auth\Basic -Value $true``

``Set-Item -Path WSMan:\localhost\Service\Auth\NTLM -Value $true``

Allow Unencrypted (for lab environments)

``Set-Item -Path WSMan:\localhost\Service\AllowUnencrypted -Value $true``

Restart WinRM

``Restart-Service WinRM``

Now Test Port 5985 From ****Controller****

``nc -zv <windows_ip> 5985``

If that says:

****succeeded****

Run:

`nano inventory.txt`

add this:

<img width="394" height="327" alt="image" src="https://github.com/user-attachments/assets/dffb520a-a584-4d58-9fac-f55c7b966569" />

Exit and Save

****ansible windows -i inventory.txt -m win_ping****

**Deliverable 11. Rerun the playbook with successful pings on wks1 and mgmt1 similar to the one below**


<img width="752" height="148" alt="image" src="https://github.com/user-attachments/assets/448c275b-2931-46b0-806f-dbf90f054695" />

## Software deployment using win_chocolatey

Construct a new playbook within the roles directory called windows_software.yml. This is a simple playbook that uses built-in ansible functionality as opposed to a downloaded role. The list of tasks below will use a module called win_chocolatey which is a package manager for Windows similar to apt-get or yum that is becoming more popular in enterprises.

.yml file:

**Create the file:**

`nano roles/windows_software.yml`

<img width="793" height="269" alt="image" src="https://github.com/user-attachments/assets/b7f68bb1-a469-4db7-9262-30df7c930d73" />

# Deliverable 12.  Provide a screenshot showing the successful playbook run and software installation.

<img width="609" height="278" alt="image" src="https://github.com/user-attachments/assets/5c20ae71-7572-4f39-ae61-64821ce0b352" />

Run:

<img width="1004" height="241" alt="image" src="https://github.com/user-attachments/assets/c7548d4d-8d80-45df-8235-c744762a9430" />

**Deliverable 13.  Provide a screenshot from an ssh session to mgmt01 that displays installed packages similar to the one below, notepad++ should be there.**

<img width="1060" height="411" alt="image" src="https://github.com/user-attachments/assets/61560432-1fa6-4386-a076-c71b9b77816f" />




























































