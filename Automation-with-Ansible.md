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































<img width="729" height="258" alt="{C2FB84A4-D308-44E8-A998-1E1872438BB9}" src="https://github.com/user-attachments/assets/dde8bc2b-7966-428b-bb41-50abc1b58bd8" />



