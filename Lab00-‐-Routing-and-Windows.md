# Objective

The objective of this lab is to build a simple, reliable network environment that serves as the foundation for future labs. This lab integrates knowledge from Systems Administration 1 and Network Protocols, focusing on proper environment configuration, host setup, and network reliability.

# OS Configuration

Configure pfSense similarly as you did during SYS255.  If you run into trouble, here's the link to the [SYS255 Lab that covers pfSense](https://drive.google.com/open?id=1a-Kwc611NmL5LO5RuOpHpx0TWYslicZX).  A couple pointers:
It will take a minute or so for a timeout to occur when configuring interfaces.  It is waiting for a dhcp server that just does not exist.
We are not using VLANs
VMX0/em0 and VMX1/em1 are WAN and LAN respectively
Your WAN interface will be set to your assigned IP, while the LAN IP will be set to 10.0.5.2/24
Your WAN upstream gateway address is 10.0.17.2

● Select Option 2 to Set IP Addresses, Pick 1 - WAN vmx0

● Configure IPv4 address WAN interface via DHCP?: n

● Enter your new WAN IPv4 address: Refer to Network Assignments Link

● Enter the new WAN IPv4 subnet bit count: 24

● For WAN enter the new IPv4 upstream gateway address of 10.0.17.2 (refer to the
diagram)

● Configure IPv6 address WAN interface via DHCP6?: n

● Enter the new WAN IPv6 address: <ENTER> for none

● Do you want to revert to HTTP as the webConfigurator protocol? : n

**The console screen should now show a static IP address of 10.0.17.1XX/24 (where X is your
specific number) for vmx0:**

<img width="496" height="48" alt="{1E3FEFC1-8EE3-4C67-8693-F60634D4E309}" src="https://github.com/user-attachments/assets/0e23b5cc-1c48-41fc-8bf7-be2835752117" />

Now we need to set the IP address for the other interface em1.
Select Option 2 again.

● Pick interface 2 - LAN (vmx1)

● Enter the new LAN IPv4 address: 10.0.5.2

● Enter the new LAN IPv4 subnet bit count: 24

● For a LAN press <ENTER> for none: <ENTER>

● Enter the LAN IPv6 address: <ENTER>

● Do you want to enable the DHCP server on LAN?: n

● Do you want to revert to HTTP as the webConfigurator protocol? : n

**Your console should look like similar to the following:**

<img width="500" height="44" alt="{A6E6007D-9070-4408-88DD-71618F401C45}" src="https://github.com/user-attachments/assets/0d1ed685-20dd-475f-870b-62e589af1588" />

# Windows 10 - wks01

Figure out how to adjust wks01's VMWare Network Configuration such that it is on your LAN
segment (see below)

<img width="398" height="25" alt="{D15FAAB4-235F-4AF8-8590-FD758BFE7CB3}" src="https://github.com/user-attachments/assets/57508892-add6-4676-a699-77158e8e5df2" />

Turn your wks01 VM on and open up a console. This may take some time the first time you
launch the VM. Go ahead and configure the VM.
Make sure to secure all privacy features (just say no) and skip network configuration during
setup but make sure you have the following network configuration items taken care of following
installation:

<img width="497" height="629" alt="{812286CC-0204-486E-A71C-58D475028333}" src="https://github.com/user-attachments/assets/38fa70ae-dfeb-4852-90e3-b614f23e9577" />

Go through the normal configuration steps:
During 1st boot, the setup asks to “Connect Now to Save Time Later” > Select No
Username: yourname (you may need to add a new local administrative user)
Adjust your privacy settings by turning everything off when prompted
Give wks01 a static IP address of 10.0.5.100, netmask of 255.255.255.0 and a gateway and DNS of 10.0.5.2 (your fw01 LAN interface).  
Give your system a hostname of wks01-yourname.

<img width="585" height="122" alt="image" src="https://github.com/user-attachments/assets/1ec1c179-d5cd-4c58-aa42-a4fa23ca98ae" />

<img width="285" height="67" alt="image" src="https://github.com/user-attachments/assets/cdf91a40-c423-4c8f-ac53-8efca333fad8" />

Your Windows 11 system, WKS01, should be able to ping your LAN's default gateway 10.0.5.2 and resolve and ping google.com

<img width="615" height="387" alt="image" src="https://github.com/user-attachments/assets/71aba3bb-56d3-470d-86a5-21ae29676183" />

# AD01 - Server Core

Make sure AD01 is on your SYS265-LAN network

<img width="398" height="22" alt="image" src="https://github.com/user-attachments/assets/8a53625e-3f8e-45f2-b2ef-20c3eb71c046" />

Change and record the new administrator password for the Server Core machine.

Using sconfig, configure the following:

Network Settings

	`IP:  10.0.5.5`
	`Netmask: 255.255.255.0`
	`Gateway: 10.0.5.2`
	`Preferred DNS: 10.0.5.2`

Computer Name:  ad01-yourname

Manual Windows Update

<img width="670" height="435" alt="image" src="https://github.com/user-attachments/assets/0f224593-7891-425f-b13b-544238d8fa9e" />

<img width="672" height="390" alt="image" src="https://github.com/user-attachments/assets/3f8b9b23-5b37-4d83-a968-f5ee3b736b9e" />

## Installing AD on Server Core.

In previous courses, you have relied on the GUI to install AD.  This time, we will use powershell.

On AD01, invoke Powershell and use the CLI to install Active Directory and create a new Forest with a Domain Name of yourfirstname.local (not hermione.local…)

<img width="784" height="131" alt="image" src="https://github.com/user-attachments/assets/feefef1c-f198-4690-9c43-c6795d238d46" />

Install the Forest with the following command:

<img width="943" height="258" alt="image" src="https://github.com/user-attachments/assets/7adba462-056f-48d6-92e4-107262474ede" />

When complete, you should be able to show that you are the Domain Admin account of yourname.local, and NOT the Local Admin Pre-AD account (this Local Admin account is suppressed on Domain Controllers, but not on Member Servers or Clients):

<img width="312" height="57" alt="image" src="https://github.com/user-attachments/assets/9112033b-14e5-4e84-ba36-3ae5de4f9e68" />

# Configure MGMT01

MGMT01 is a Server 2022 with GUI.  Its job will be to remotely manage any server core systems.  It should be configured with Network Adapter 1 on SYS265-LAN-your.name just like the other LAN based VMs.

<img width="398" height="29" alt="image" src="https://github.com/user-attachments/assets/81da4e0c-65bb-4bbd-aade-aa1951abf972" />

Using `sconfig` from command prompt, make updates manual

 `MGMT01 should have the IP address of 10.0.5.10`

 `gateway of 10.0.5.2`

 `DNS should be set to the IP of the new DNS server`

 `Hostname should be mgmt01-firstname`

 `Join it to your domain`

(use the previous steps from ad01 but this time join your domain)

<img width="391" height="136" alt="image" src="https://github.com/user-attachments/assets/8b0bff0f-f9d5-4196-8971-b172e551bfbf" />

After rebooting mgmt01, make sure you login to the domain, and not the local host.

On MGMT01, figure out how to Install the following features on mgmt01:


<img width="1052" height="481" alt="image" src="https://github.com/user-attachments/assets/ba742416-5df4-4fe6-94f3-3f244c2fc115" />

<img width="784" height="559" alt="image" src="https://github.com/user-attachments/assets/013bafb9-725b-4425-961d-0bb8ff229dff" />

Click Next (3x) 

Click Install

Using Server Manager on mgmt01, add ad01 to the list of managed servers.

<img width="1050" height="301" alt="image" src="https://github.com/user-attachments/assets/1a0ddef6-2971-4004-8cbe-aa464c10c60c" />


# Domain Users

Using Active Directory Users and Computers, create the following domain named users:
* first.lastname (domain named user)

<img width="435" height="378" alt="image" src="https://github.com/user-attachments/assets/837f1a77-5845-4f3f-9323-b76d1d47ae2c" />

* first.lastname-adm (domain named admin)

<img width="435" height="377" alt="image" src="https://github.com/user-attachments/assets/8e80e9bf-22b6-434d-ad60-c9809f348782" />

Add your -adm account to the Domain Admins group

<img width="411" height="313" alt="image" src="https://github.com/user-attachments/assets/5dba773f-2c45-412a-b57b-1cdd2bd22d5b" />

#DNS

Create a Reverse Lookup Zone for the 10.0.5 network

<img width="752" height="525" alt="image" src="https://github.com/user-attachments/assets/33da25d0-6a39-4d57-ae22-b30499ac6ab2" />

<img width="500" height="392" alt="image" src="https://github.com/user-attachments/assets/baa09691-dbca-4b7d-a9d3-e47d2ee1c653" />

Create an A record and PTR record for fw01-yourname

<img width="750" height="525" alt="image" src="https://github.com/user-attachments/assets/006ba17c-a919-4b1a-abf3-7cb6ed2b8503" />

<img width="341" height="353" alt="image" src="https://github.com/user-attachments/assets/f5b3d6ca-5ee7-4ff7-b91a-1bec478c4619" />

Manually add the PTR records for ad01 and mgmt01. Your PTR records should look similar to this:

<img width="752" height="526" alt="image" src="https://github.com/user-attachments/assets/835a9125-00dd-422d-ae58-cb8c645dd05d" />

(Make sure to change the DNS on wks01 from 10.0.5.2 to 10.0.5.5)

<img width="285" height="149" alt="image" src="https://github.com/user-attachments/assets/dedab273-d9d6-4906-8bf1-9d0aeb53e4bd" />

## Deliverable 1:  Invoke powershell on mgmt01 and query the active directory for your three Windows computers:

<img width="976" height="510" alt="image" src="https://github.com/user-attachments/assets/4316e61e-ae8b-4d05-a00b-ea3b28e05bf1" />

## Deliverable 2:  Enumerate your two named Domain Users (adjust filter for your name)

<img width="828" height="512" alt="image" src="https://github.com/user-attachments/assets/8ffb2b92-35a4-40f4-a680-1fca49d9a819" />

## Deliverable 3:  Print your DNS Server address and DNS A Records.

<img width="963" height="247" alt="image" src="https://github.com/user-attachments/assets/65c40cc5-75d7-49b3-830e-a58e87b63d1e" />

## Deliverable 4:  Check the first 3 hops of your route.  Your network route should go through fw01's LAN interface(10.0.5.2) to the WAN default gateway 10.0.17.2 and then out through the CYBER.LOCAL default gateway on the 192.168.4.0/24 Network.  You can use the powershell or the traditional tracert method.  Provide a screenshot.

<img width="834" height="219" alt="image" src="https://github.com/user-attachments/assets/b1cec1b7-4c71-4557-92af-198c6af97d38" />

## Deliverable 5:  Deliverable 3 asked for A records.  Figure out how to enumerate all the PTR records.  Provide the command and the output PTR records.  Here's what the output should look like:

<img width="961" height="201" alt="image" src="https://github.com/user-attachments/assets/44925cd6-1940-4f29-97c7-c9223d849391" />

## Deliverable 6: Tech Journal - This is similar to last term. This week’s journal should include a course journal page for SYS265 that has an initial entry, and include your notes from your environment configuration (in far more detail than the example). Make sure you include a list of at least 3 terms or topics from the lecture or lab that you want to learn more about, and your research results. Be sure to add your instructor’s GitHub account as a collaborator if your wiki is not public.  

# Topics or Terms for Further Learning

DNS Resolution in Active Directory Domains:
I want to learn more about how domain-joined devices resolve domain controller names and the role of SRV records in AD.

Group Policy Objects (GPOs) Application:
Exploring how GPOs are applied to users and computers in a domain environment and best practices for policy design.

Static IP vs. DHCP in Enterprise Networks:
Understanding when static IP assignment is preferred, how it interacts with DHCP, and implications for scalability and network reliability.

# Summary

This lab reinforced the importance of a properly configured network environment and domain membership for systems administration tasks. All core steps, including static IP configuration, hostname assignment, and domain join, were completed successfully, with troubleshooting notes included for reproducibility.





























