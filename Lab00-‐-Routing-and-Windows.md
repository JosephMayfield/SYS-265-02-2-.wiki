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



