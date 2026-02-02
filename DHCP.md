<img width="640" height="276" alt="{05A02FA0-0E53-43B2-95DD-E020000BDB28}" src="https://github.com/user-attachments/assets/35933d28-8880-4588-a3d0-6524bff48e01" />

I started by accessing the pfSense web interface at https://10.0.5.2. From there, I navigated to Services → DHCP Server and made sure I was working on the LAN tab. I enabled DHCP by checking the option to turn on the DHCP server for the LAN interface.

Next, I configured the DHCP address pool by setting the range from 10.0.5.150 to 10.0.5.175. I then set the default gateway to the firewall’s LAN IP address, 10.0.5.2, so clients would know where to send traffic outside the local network. For DNS, I specified 10.0.5.5 to ensure clients used the internal DNS server.

I confirmed that the subnet mask was set to /24, which matched the LAN network configuration. Finally, I scrolled to the bottom of the page, clicked Save, and then selected Apply Changes to activate the DHCP settings.

<img width="1412" height="172" alt="{16535C4E-3D3C-4A4C-ADC3-B6EB85617C57}" src="https://github.com/user-attachments/assets/6f2333d7-2b2e-4668-8a3b-03474b20f001" />

I navigated to the Control Panel, opened the Ethernet network adapter settings, and then accessed the TCP/IPv4 properties for the connection.

I changed the network settings from “Use the following IP address” to “Obtain an IP address automatically” so the system could receive its address from the DHCP server.

<img width="485" height="556" alt="{E588C9D1-1E1F-44D6-B72B-BD9B17FAF11D}" src="https://github.com/user-attachments/assets/e2ae234a-4908-4b68-b52f-dc90188a91f3" />

I opened PowerShell and ran the commands ipconfig /release, ipconfig /renew, and ipconfig /all to release the current IP configuration, request a new DHCP lease, and verify the updated network settings.

**Deliverable 1: Log into wks01 as your named domain admin and configure the Network Adapter such that the IP address and DNS server are retrieved automatically from your new DHCP server. **

<img width="626" height="622" alt="{EFB434EB-E71F-4818-9353-8F95C13A33E1}" src="https://github.com/user-attachments/assets/eaf10bfd-9b66-4ced-9feb-52f68d1c8cb7" />

<img width="623" height="573" alt="{716E5979-C75B-47D6-A139-D6FEA2EB3E7A}" src="https://github.com/user-attachments/assets/9ff5443e-2608-4b7f-955f-738ae8e51cfc" />


**Deliverable 2: You want to display some relevant data elements, the way you want to (instead of default screen outputs). Create a focused Powershell script “dhcp_check.ps1” (with relevant code comments) which provides at least the relevant data elements below:**

Named Domain User

IPv4 Address 

DHCP Server’s IP 

Gateway’s IP 

DNS’s IP

<img width="629" height="167" alt="{5A4DCF5D-1CDB-4E3A-AA49-F8AD43AEDC32}" src="https://github.com/user-attachments/assets/5311975a-f155-4656-ab54-d8f864c61812" />

<img width="1551" height="561" alt="{BF3A0C09-9006-413A-8663-6A6ECC8DF120}" src="https://github.com/user-attachments/assets/fd262ca4-7a49-404e-be2d-02dcc3df1aee" />







