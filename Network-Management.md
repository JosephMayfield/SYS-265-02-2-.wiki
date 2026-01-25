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

**Deliverable 1.** Take a screenshot of the output that shows some of the SNMP values from fw01 (note the nslookup to make sure of the hostname):

<img width="720" height="535" alt="image" src="https://github.com/user-attachments/assets/91cefe1f-2b78-4531-9d05-a987b54bcddc" />

# Installing and Configuring SNMPD

SSH web01-joseph or web01-(yourname):

<img width="645" height="199" alt="image" src="https://github.com/user-attachments/assets/0a55fa84-02ce-43f1-87d2-3ef352a34414" />

Installing SNMP Server (Again):

`sudo yum install net-snmp-utils`

<img width="960" height="611" alt="image" src="https://github.com/user-attachments/assets/03052c87-6664-4c4c-8fab-7d65096e289b" />

# Configuring SNMPD.conf:

<img width="565" height="86" alt="image" src="https://github.com/user-attachments/assets/c1f22ab4-85e5-428d-a4c2-fffb80df6fa5" />

**install nano:**

`sudo dnf install -y nano`

`sudo nano snmpd.conf`

**Delete everything within the file and then put in the script below:**

<img width="628" height="104" alt="image" src="https://github.com/user-attachments/assets/4a027c32-0f72-4d4c-ad9e-16fe6711c601" />

**Enabling port 161/UDP:**

<img width="660" height="36" alt="image" src="https://github.com/user-attachments/assets/1f885b66-a009-4e30-a08c-cb77597b3a90" />

**SNMPD Status**

<img width="887" height="324" alt="image" src="https://github.com/user-attachments/assets/e47b80ad-0c0c-4d19-b613-d980a995a0da" />

**Deliverable 2. Provide the output from the following command run on nmon01.**

<img width="499" height="69" alt="image" src="https://github.com/user-attachments/assets/fbeaaab3-fe75-4eda-aaab-c5df65efd906" />

# SetUp SNMP on Windows Boxes

ad01-joseph or ad01-(yourname):

Features:

<img width="251" height="37" alt="image" src="https://github.com/user-attachments/assets/55972158-3771-4c11-bd35-56603678bfd3" />

mgmt01-joseph or ad01-(yourname):

Features:

<img width="238" height="63" alt="image" src="https://github.com/user-attachments/assets/8dc1e6aa-5e53-4230-97c4-8b2ca0e2e967" />

Install:

<img width="579" height="316" alt="image" src="https://github.com/user-attachments/assets/1f3e9964-25a7-4fac-8a67-b46035c29860" />

Enable Remote Management on ad01-joseph or ad01-(yourname)

Right-Click AD01, then click Computer Management:

<img width="838" height="218" alt="image" src="https://github.com/user-attachments/assets/e91bb09b-a78e-4665-abc0-9c4396599057" />

Error As Expected:

<img width="410" height="352" alt="image" src="https://github.com/user-attachments/assets/bf3c03a7-de7c-41e0-af0b-e07112b60010" />

How To Fix The Error:

<img width="842" height="97" alt="image" src="https://github.com/user-attachments/assets/8b1ec7ae-2317-4291-b8be-382613741c1d" />

No More Error:

<img width="539" height="302" alt="image" src="https://github.com/user-attachments/assets/d937beb8-2768-4363-82d1-f776c5d2090b" />

SNMP Service Properties Change:

Click on Services and Applications

<img width="189" height="85" alt="image" src="https://github.com/user-attachments/assets/05bf145e-f242-46aa-821e-ffb1e46b8a83" />

Then Scroll Down Untill You See SNMP Services

<img width="363" height="22" alt="image" src="https://github.com/user-attachments/assets/66e2cc17-f1b7-459c-9a9b-111baed513c8" />

Double-click on it, Go To Security 

<img width="404" height="477" alt="image" src="https://github.com/user-attachments/assets/d0e8ebcb-a377-4d41-a621-497dc9c23045" />

Click Add, then Apply Your Changes by Clicking Add then Apply: 

<img width="329" height="133" alt="image" src="https://github.com/user-attachments/assets/a3f14411-4605-442d-bcd1-cb3667c7d784" />

Make sure To Also Add nmon01-joseph or nmon01-(yourname)

<img width="404" height="210" alt="image" src="https://github.com/user-attachments/assets/4fb85a9b-f71e-44a6-969b-4d94b82143bf" />

Restarting SNMP:

<img width="376" height="175" alt="image" src="https://github.com/user-attachments/assets/1e6083f5-dcb3-43a3-88ee-3a232fc220f0" />

Query ad01-joseph from nmon01-joseph:

<img width="652" height="35" alt="image" src="https://github.com/user-attachments/assets/81a9dd84-b127-4160-9823-f1c2183a5f1f" />

**Deliverable 3. Provide the output of the SNMP system values on ad01 with the following command**

<img width="960" height="171" alt="image" src="https://github.com/user-attachments/assets/3676ebd6-58b2-4ca4-8053-f0efe110f8dd" />

# Capturing snmp packets nmon01->web01

Find your ens using 

`ip -br link`

<img width="698" height="73" alt="image" src="https://github.com/user-attachments/assets/3d210fad-c44e-48a5-8883-0df48c1802d7" />

**Deliverable 4. Provide a screenshot from the tcpdump session on web01 that shows the clear text community string. Remember, anyone in a position to grab packets between nmon01 and the target can see this string.**

<img width="524" height="194" alt="image" src="https://github.com/user-attachments/assets/aef636ee-af5e-47a7-aef5-05fffbc1ac2e" />

<img width="960" height="562" alt="image" src="https://github.com/user-attachments/assets/11b15dfc-38c8-4a5a-b38f-fb82e297aa4e" />

**Deliverable 5:  Make sure you include at least 3 topics/articles from the lecture or lab that you were unfamiliar with, and your research results.**

One thing I didn’t know before is SNMP community strings, their use, and the way they work as a kind of authentication. I have found out that community strings, as they are used in SNMPv1 and SNMPv2c, work as a kind of shared password, although they are sent unencrypted with every request. That is the reason the community string appears as a plain string during the capture. This is a major security flaw in older SNMP versions.

Another thing I learned was packet sniffing with the help of tcpdump. I learned about how tcpdump directly interacts with the network interfaces and why it requires super-user privileges to do so. I learned about the filter "udp port 161," which helps to limit the packets to the required data only. I also learned about the ASCII flag (-A) and how it helps to reveal information such as community strings.

I learned about the differences in security levels of SNMPv1 and SNMPv2. I didn’t understand that SNMPv3 has encryption and better authentication. Making a comparison of the two helped me understand the importance of using SNMPv3 and the danger of using SNMPv1 and SNMPv2c.

As a whole, the lab demonstrated how important well-secured network management protocols were and how easily information could be compromised through a process called packet capturing. Seeing the community string in plain text was a good demonstration of why one should avoid older versions of SNMP.









































































