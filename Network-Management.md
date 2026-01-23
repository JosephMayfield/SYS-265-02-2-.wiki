# Lab: Network Management 
In this lab, we are going to configure SNMP services on fw01, web01 and ad01.  We are going to configure a network monitoring system called nmon01, where we will query our systems for SNMP properties.
## Prerequisites
* Set up web01: 10.0.5.200/24; web01-Name; usual setup
* AD is happy, & DNS Names are resolving
## Configure fw01's SNMP Service
* Figure out how to enable SNMP services on pfSense.  Fill out the SNMP Daemon settings, and pay attention to the community string.  Make sure to Bind SNMP to the LAN interface. Use your name for the System Contact. 

# Configure Web01
* **Set up web01: 10.0.5.200/24; web01-Name; usual setup**
* **AD is happy, & DNS Names are resolving**

<img width="400" height="27" alt="image" src="https://github.com/user-attachments/assets/75bb40ab-be28-4051-b8de-08b53effd644" />

Log in and type

`sudo nmtui`

Set up your IP Address, Gateway, DNS, and Domain like below: 

<img width="603" height="271" alt="image" src="https://github.com/user-attachments/assets/75b97985-49b5-4048-b0b0-8234181f1ff0" />

Change Hostname like below:

<img width="424" height="112" alt="image" src="https://github.com/user-attachments/assets/4465bc94-2319-4b20-99d0-b09a66c4079a" />

Create a new sudo user (**yourname-loc**)

<img width="489" height="114" alt="image" src="https://github.com/user-attachments/assets/d4eb52fb-9f46-477a-8529-5f23d29cb2d0" />

Logout and sign back in with your new user

<img width="323" height="79" alt="image" src="https://github.com/user-attachments/assets/79aa4f9b-150d-4de1-9b9f-87e10efd8214" />

# Dns Records
Go to Mgmt01 and put the Forward and Reverse Look Up Zones for Web01

<img width="343" height="352" alt="image" src="https://github.com/user-attachments/assets/fc0cb2c8-53df-46be-a3fc-038a06947643" />

Dns Records Done Properly

<img width="551" height="163" alt="image" src="https://github.com/user-attachments/assets/5b865363-9a92-4c85-ad85-d45bd388f164" />

# Configuring SNMP

<img width="179" height="484" alt="image" src="https://github.com/user-attachments/assets/2916fed3-d6e2-41a3-96e4-ea809120d05f" />

<img width="1049" height="290" alt="image" src="https://github.com/user-attachments/assets/3950825d-eba2-4729-9cd9-2247aa7d5919" />

<img width="1040" height="172" alt="image" src="https://github.com/user-attachments/assets/8f795fe2-5d6b-492a-8fd7-15dcec733b53" />

Restart SNMP

<img width="130" height="68" alt="image" src="https://github.com/user-attachments/assets/f200e7d3-860e-43a2-a579-d142ffe9916f" />

# Configure nmon01-james

<img width="398" height="24" alt="image" src="https://github.com/user-attachments/assets/0f46b095-8341-493e-81d3-371236b1c900" />

Network Configuration

`sudo nmtui`

Set up your IP Address, Gateway, DNS, and Domain like below (Again): 


<img width="598" height="264" alt="image" src="https://github.com/user-attachments/assets/4e542317-edf9-4286-bd7a-ddf1c110c1cb" />

Change Hostname like below (Again):

<img width="423" height="111" alt="image" src="https://github.com/user-attachments/assets/89f55551-d3bc-4f6a-9db5-d8bc2c539a66" />

Create New Sudo User like before

`sudo useradd -m yourname-loc`

`sudo passwd joseph-loc`

`sudo usermod -aG wheel joseph-loc`

`exit`

Logout and sign back in with your new user

<img width="417" height="141" alt="image" src="https://github.com/user-attachments/assets/fb74a80d-bafe-4251-98fe-f4c959b3e087" />

Go to Mgmt01 and put the Forward and Reverse Look Up Zones for Nmon01

<img width="398" height="453" alt="image" src="https://github.com/user-attachments/assets/b5a018e7-39d9-4ba7-a333-441a2da936fe" />

Dns Records Done Properly

<img width="550" height="206" alt="image" src="https://github.com/user-attachments/assets/f975fb2c-4fe3-4c8a-8663-1e140592b96c" />

SSH into Nmon01 from Mgmt01 using PowerShell or Putty:

<img width="739" height="331" alt="image" src="https://github.com/user-attachments/assets/3f49f656-1218-4a4e-bb8d-34761f5f4163" />

# Install SNMP Client
Installing SNMP:

`sudo yum install net-snmp-utils`

<img width="596" height="140" alt="image" src="https://github.com/user-attachments/assets/870ba913-6106-40fb-b5f2-da6f17a0d34c" />

nslookup won't work at first; install it. 

Install `nslookup` using: 

`dnf install -y bind-utils`

Deliverable 1. Take a screenshot of the output that shows some of the SNMP values from fw01 (note the nslookup to make sure of the hostname):

<img width="720" height="535" alt="image" src="https://github.com/user-attachments/assets/91cefe1f-2b78-4531-9d05-a987b54bcddc" />

# Installing and Configuring SNMPD

SSH web01-joseph or web01-(yourname):

<img width="645" height="199" alt="image" src="https://github.com/user-attachments/assets/0a55fa84-02ce-43f1-87d2-3ef352a34414" />

Installing SNMP Server (Again):

`sudo yum install net-snmp-utils`

<img width="960" height="611" alt="image" src="https://github.com/user-attachments/assets/03052c87-6664-4c4c-8fab-7d65096e289b" />
































