# Network Management - Project SYS-265-02 1/25/2026

**Team Mates:** Joseph Mayfield

**Software In Use:** Zenoss
* We got Zennos in one of the options from the assignment options. 

**VM:** nmon01-joseph

**Part 0 — Before you install (do this first)**

* 0.1 Set nmon01 basics

On **nmon01:**

`hostnamectl`

`ip a`

<img width="330" height="37" alt="image" src="https://github.com/user-attachments/assets/73c8d56f-ebec-499a-a5d5-4b669f616ad0" />

<img width="808" height="248" alt="image" src="https://github.com/user-attachments/assets/3379d033-68eb-436a-9eba-91e73872c8ed" />

Make sure:

nmon01 has a **static IP**

You can **ping** your Windows + Linux hosts

ping -c 4 ad01_ip

<img width="503" height="185" alt="image" src="https://github.com/user-attachments/assets/22814234-be43-4c75-b806-3c1baf38d667" />

ping -c 4 web01_ip

<img width="565" height="168" alt="image" src="https://github.com/user-attachments/assets/d00d18a9-4e19-4a55-904b-8a028ff43779" />

If ping fails, fix networking first (wrong IP/DNS/gateway/firewall).

# Part 1 — Install Zenoss on Rocky (nmon01)
Zenoss Core installs easiest on modern Rocky via **Docker** + **Compose.**

**1.1 Update Rocky**

`sudo dnf -y update`

(This will take a minute, so be patient.) 

`sudo reboot`

After reboot, log back in.

**1.2 Install Docker + Compose plugin**

`sudo dnf -y install dnf-plugins-core`

<img width="631" height="101" alt="image" src="https://github.com/user-attachments/assets/e7deda32-878c-4bf3-92ad-b3e2654751f0" />

`sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo`

<img width="975" height="74" alt="image" src="https://github.com/user-attachments/assets/f7434007-8b0b-496e-a921-f1e98c5761ed" />

Remove the podman docker, it'll conflic with the install below

<img width="521" height="23" alt="image" src="https://github.com/user-attachments/assets/fb1a1c9d-a93a-465c-92c0-128406375d1e" />

`sudo dnf -y install docker-ce docker-ce-cli containerd.io docker-compose-plugin`

<img width="1048" height="134" alt="image" src="https://github.com/user-attachments/assets/85bdc5cd-5bf5-49bf-a829-d114c7f3839b" />






















