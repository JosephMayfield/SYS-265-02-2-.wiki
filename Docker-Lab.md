# New VM: docker01
IP Address: **10.0.5.12**

Hostname: **docker01-joseph |** **(yourname)**

<img width="627" height="143" alt="{3BFE75D8-CC61-4E0F-9C6B-BE35E6D07DF0}" src="https://github.com/user-attachments/assets/80f45d84-5afe-449a-9180-ff70871152be" />

**Heads Up:** As discussed earlier, there’s Doc Drift throughout, so please focus & proceed accordingly.


Network system, DNS records, hostname, domain suffix, named sudo user, & disable remote root SSH … just via Ubuntu and not CentOS. 

Note: Ubuntu has a different group for admins than RockyOS. **(Hint: use the id command as champuser to figure out what groups your named admin should be in).**

## Docker Configuration

**Docker Network Device: **

<img width="402" height="27" alt="{62705822-2140-4A0F-BEA6-9C384C04E915}" src="https://github.com/user-attachments/assets/1d5e910b-c15c-4f0d-a458-ea772dd4aff7" />

## Open the console and log in to docker01

**User:** `champuser`

**Password:** `Ch@mpl@1n!25` (This will be changed in the future of this lab)

## To begin, enter bash

<img width="213" height="33" alt="{4E5B99CF-69F2-48EF-BD06-98420EEEBED5}" src="https://github.com/user-attachments/assets/d3dc3c78-a002-4ff6-8b64-b35ce4b685c7" /

## Creating a new Sudo User

`sudo useradd -m joseph && sudo passwd joseph`

## Add joseph to the sudo group (Debian "admin" group)

sudo usermod -aG sudo joseph

## Change my root account password from champlain password

`sudo passwd root`

## Change the system hostname to whatever is appropriate

`sudo hostnamectl set-hostname docker01-joseph`

`exit`

## Configure Network settings with Netplan

`sudo nano /etc/netplan/00-installer-config.yaml.`

Looks like:

<img width="1271" height="246" alt="image" src="https://github.com/user-attachments/assets/ac199e3d-ca08-47f8-b6a7-7b1888942871" />

`sudo netplan apply`

**`ip addr` to ensure changes:**

<img width="823" height="286" alt="image" src="https://github.com/user-attachments/assets/8b836b7b-4943-4882-a76c-1e5ad5a3e22b" />

`sudo nano /etc/hosts`

**Looks like:**

<img width="769" height="213" alt="image" src="https://github.com/user-attachments/assets/f0b0c803-8960-4aa8-9854-3ddd68c3077e" />

**Update cloud.cfg to save the new hostname**

**Looks like:**

<img width="1122" height="292" alt="image" src="https://github.com/user-attachments/assets/9f29a8ce-d0a6-4166-9fd1-d303694d5d45" />

**As an alternative, the hostname can be made persistent using:**

`sudo hostnamectl set-hostname my.persistent.hostname`

In my case, I modified the cloud.cfg file instead.

**Disable remote root SSH**

`sudo nano /etc/ssh/sshd_config`

**Uncomment and Set PermitRootLogin to no**

**Looks like:**

<img width="881" height="610" alt="image" src="https://github.com/user-attachments/assets/baa0780b-e438-44a2-ba17-cd10c3cd3cb2" />

`sudo systemctl restart ssh`

`sudo systemctl enable ssh`

`sudo systemctl start ssh`

`sudo systemctl status ssh`

`sudo systemctl restart ssh`

**Looks like:**

<img width="978" height="730" alt="image" src="https://github.com/user-attachments/assets/8d807ad2-4cdb-45bd-a5a5-e9f6f316b12b" />

## Create DNS records for docker01-joseph on mgmt01-joseph

* Go to MGMT01:

**Go to mgmt01-joseph --> Server Manager --> DNS Manager --> Forward Lookup Zone**

**New 'A' Host:**

<img width="751" height="526" alt="image" src="https://github.com/user-attachments/assets/c6618669-3fae-4b39-8b6d-e088c1de7c93" />

* Reload the Forward and Reverse Lookups show it shows **static**

## Go to DOCKER01:

**Join docker01-joseph to the domain**

**Back on docker01-joseph VM**

`sudo apt-get update`

`sudo apt install realmd`

`realm discover joseph.local`

**Looks like:**

`<img width="830" height="781" alt="image" src="https://github.com/user-attachments/assets/d1b03c3d-39be-4b60-b9d2-0433264ae624" />`

`sudo apt install sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit`

`sudo realm join joseph.local`

`realm list`

Looks like:

<img width="427" height="281" alt="image" src="https://github.com/user-attachments/assets/1b301f7a-1e60-47a2-b30f-fcb94f58ef92" />

# Deliverable 1. Screenshot showing PuTTY or powershell SSH session from mgmt01 (use hostname, not ip address). Elevate to root using sudo -i and within the session, ping champlain.edu.

* Back on mgmt01-joseph --> Powershell --> ssh joseph@docker01-joseph

**Looks like:**

<img width="247" height="51" alt="image" src="https://github.com/user-attachments/assets/bbc9faf8-9060-40a7-8e4e-2ce6897b4e9e" />

<img width="639" height="521" alt="image" src="https://github.com/user-attachments/assets/5db22680-b037-4a78-8a17-f759cff97249" />

# Install Docker on Docker01

**Back on docker01-joseph**

**First, update your existing list of packages:**

`sudo apt update`

**Next, install a few prerequisite packages which let apt use packages over HTTPS:**

`sudo apt install ca-certificates curl gnupg`

**Then add the GPG key for the official Docker repository to your system using the modern keyring method:**

`sudo install -m 0755 -d /etc/apt/keyrings`

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg`

`sudo chmod a+r /etc/apt/keyrings/docker.gpg`

**Update the package database with the Docker packages from the newly added repo:**

`sudo apt update`

**Verify that you are about to install from the Docker repository instead of the default Ubuntu repository:**

`apt-cache policy docker-ce`

**You’ll see output indicating that Docker is available from the Docker repository. The version number will vary, but you should see the Docker repository URL in the output.**

**Finally, install Docker:**

`sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`

**Docker should now be installed, the daemon started, and the process enabled to start on boot. Check that it’s running:**

`sudo systemctl status docker`

# Deliverable 2. Confirm the Docker Service is running and provide a screenshot similar to the one below:

* On docker01-joseph it Looks like:

<img width="1311" height="401" alt="image" src="https://github.com/user-attachments/assets/d2b83f2f-55d4-455f-93ef-a4b9642746df" />

# Deliverable 3. Confirm that your sudo user can access and print out version information

`sudo docker version`

**Looks like:**

<img width="532" height="516" alt="image" src="https://github.com/user-attachments/assets/23992e30-874b-447b-9cb0-e353ec9e0f09" />

# Deliverable 4. After running the docker hello world application as your named user & providing a screenshot similar to the one below, explain what has happened?

`sudo docker run hello-world`

**Looks like:**

<img width="728" height="496" alt="image" src="https://github.com/user-attachments/assets/d12b791a-3e19-4c19-a837-59e3fa706edd" />

### Installing Docker Compose

**The following command downloads the release and saves the executable to /usr/local/bin/docker-compose, making it globally accessible:**

`sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

**Set executable permissions for the docker-compose command:**

`sudo chmod +x /usr/local/bin/docker-compose`

**Verify the installation:**

`docker-compose --version`

**Outputs:**

<img width="1311" height="174" alt="image" src="https://github.com/user-attachments/assets/4a201088-f687-4922-88a2-4a96c8931537" />

# Deliverable 5. Provide a screenshot similar to the one below that shows the docker-compose version.

**Looks like:**

<img width="1311" height="178" alt="image" src="https://github.com/user-attachments/assets/b0f57a4c-dcdf-45f9-96e8-342e8a61bf7a" />

### Hello SYS265

The following command pulls down an Arch Linux based [docker image](https://hub.docker.com/_/archlinux), invokes it in a container, and runs /bin/echo "HELLO SYS265 SNOWY DAYS '' before deleting the container.

`docker run --rm archlinux:latest /bin/echo "HELLO SYS265 SNOWY DAYS"`

# Deliverable 6. Provide a screenshot similar to the one below showing your "Hello Message"

**Looks like:**

<img width="851" height="218" alt="image" src="https://github.com/user-attachments/assets/f774cff2-1bd2-49bc-88b6-be2d2984f9f7" />

**Listing docker images:**

<img width="1314" height="111" alt="image" src="https://github.com/user-attachments/assets/e634f37d-5cdf-4048-8cdf-3718757c0563" />

### Docker Arch Linux Container - do the following commands:

**Print out the current version of Ubuntu on docker01**

`cat /etc/lsb-release Print out the current version of docker01's linux kernel`

`echo "Current Kernal is: $(uname -a)" `

**Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt.**

**Print out the kernel being used by the Ubuntu container.**

`sudo docker run -it archlinux /bin/uname -a`

# Deliverable 7. Provide a screenshot similar to the one below and an answer to the question: Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?

**All of this looks like:**

<img width="1275" height="207" alt="image" src="https://github.com/user-attachments/assets/44478c04-8f6d-423a-8ae3-0903280ce8f0" />

**What is happening is that containers share the host system’s kernel. Unlike virtual machines, Docker containers do not run their own separate kernel. Instead, they operate as isolated processes on the host and rely directly on the host’s kernel.**

**In my case, I am running an Arch Linux container using the archlinux image on an Ubuntu 24.04 host. Although the container provides an Arch Linux userspace, including its own package manager, libraries, and utilities, it still uses the Ubuntu host’s kernel version 6.8.0-35-generic #35-Ubuntu.**

### Docker Web Application

**The following command will pull down the image, application and dependencies associated with a simple python web application.**

`sudo docker run -d -P docker/getting-started`

**Looks like:**

<img width="738" height="365" alt="image" src="https://github.com/user-attachments/assets/beea6046-e938-4f0d-a684-deea191f9b68" />

# Deliverable 8. Research the docker run command. What does the -d and -P mean?

**The docker run command runs a command in a new container which will pull and start the container. -d stands for --detach and it runs the container in the background (detached mode) instead of attaching my terminal to it. -P stands for “publish all exposed ports” and it automatically maps all exposed ports from the container to random available ports on the host machine.**

**Research:**

<img width="656" height="215" alt="image" src="https://github.com/user-attachments/assets/3439028b-1ee5-4f87-80ee-5e1306867166" />

### Docker Networking

`sudo docker ps`

**We will call this PortX and it Looks like:**

<img width="1283" height="65" alt="image" src="https://github.com/user-attachments/assets/8ad36a1a-bd04-4397-b4cf-ae1f0cdffd9b" />

Docker has configured packet forwarding on the host operating system. Any traffic sent to the specified host port (PortX/tcp) is forwarded to the containerized application listening on port 80/tcp. You must allow the dynamically assigned host port, 32768/tcp in this case as shown in `docker ps`, through firewalld to ensure external access.

### Allow Port 32768

**So back on DOCKER01 VM execute the following commands:**

`sudo ufw allow 32768/tcp`

**Check UFW Status**

`sudo ufw status`

**Enable UFW (if not already enabled)**

`sudo ufw enable`

**Check if Port is Allowed**

`sudo ufw status | grep 32768`

**Looks like:**

<img width="545" height="193" alt="image" src="https://github.com/user-attachments/assets/c284f993-020d-40e1-9b52-b39e21f7e690" />

**Differences between firewalld and ufw:**

<img width="550" height="676" alt="image" src="https://github.com/user-attachments/assets/22348028-1cd3-4cd2-9e95-8fbcf5b281d4" />

# Deliverable 9. Screenshot showing a browsing session between mgmt01 and docker01 on the port shown in docker ps (you may have another port)

Go back to MGMT01

**Looks like:**

<img width="424" height="195" alt="image" src="https://github.com/user-attachments/assets/8a692bd4-d9fc-4a4b-8d84-ea5c7757f783" />

**stop the testapp and ssh back to docker01 via mgmt01:**

`sudo docker ps`

`sudo docker stop sharp_mestorf`

`sudo docker ps`

Looks like:

<img width="958" height="193" alt="image" src="https://github.com/user-attachments/assets/a81362e6-9a1f-4d4b-87fe-5dcc00e3d9e7" />

### Dockerized Wordpress

In this example, we will use a docker compose file (docker-compose.yml) to identify the attributes of a wordpress installation to include the operating system, software and database dependencies. We will use docker-compose (as opposed to docker run) to bring up the container.

**Docker Compose vs Docker**

**A Dockerfile is a text document with a series of commands used to build a docker images. Docker compose is a tool for defining and running multi-container applications.**

**Docker run is entirely command line based, while docker-compose reads configuration data from a YAML file, and docker run can only start one container at a time, while docker compose will configure and run multiple.**

**Parse instructions on [Quickstart: Compose and WordPress](https://github.com/docker/awesome-compose/tree/master/wordpress-mysql) to create and configure a new wordpress image. Tip: There are plenty of related sites to achieve this.**

<img width="626" height="87" alt="image" src="https://github.com/user-attachments/assets/5f39f7f7-bc2b-41f6-8fe0-d0cbfa5c9585" />

**Make a project directory back on mgmt01 using ssh:**

`mkdir WordPressProject`

`ls`

`cd WordPressProject`

**Looks like:**

<img width="433" height="92" alt="image" src="https://github.com/user-attachments/assets/0bf9cb2a-a606-40ad-aa91-bfffd865f048" />

`sudo nano docker-compose.yml`

`Won't work without copy/paste yet so don't save the file`

<img width="141" height="211" alt="image" src="https://github.com/user-attachments/assets/d80475d8-33de-4516-8b5e-26ff55995ef3" />

**Check this box:**

<img width="390" height="489" alt="image" src="https://github.com/user-attachments/assets/30cb2c88-36dc-4f5c-9c5a-81dccdafd8f5" />

### Now:

`sudo nano docker-compose.yml`

Paste the code from this link: https://github.com/docker/awesome-compose/blob/master/wordpress-mysql/compose.yaml

**right click inisde nano:**

<img width="716" height="544" alt="image" src="https://github.com/user-attachments/assets/760ab6ca-9443-4715-8a0a-80707138e5f2" />

**Ensure the contents were saved: cat docker-compose.yml**

**Looks like:**

<img width="752" height="520" alt="image" src="https://github.com/user-attachments/assets/3db896e1-1b25-407a-bca7-fb3cee22811a" />

`sudo docker-compose up -d`

**Output:**

<img width="462" height="68" alt="image" src="https://github.com/user-attachments/assets/feac9089-dfd3-49a1-a614-4333ae886d4c" />

`sudo docker ps`

**Output:**

<img width="963" height="134" alt="image" src="https://github.com/user-attachments/assets/6cf0ffeb-6a6f-48d7-af2c-5cc1688ce3ad" />

### Successful Connection to WordPress Via browser!

**Looks like:**

<img width="1084" height="825" alt="image" src="https://github.com/user-attachments/assets/625f0716-fa42-443d-956c-6fa395574e67" />

**Installing Wordpress:**

<img width="745" height="651" alt="image" src="https://github.com/user-attachments/assets/0269b177-f1eb-4a78-a2d6-ff2b72a10d3d" />


# Deliverable 10. Provide a screenshot showing a completed Wordpress installation that contains reference to the course and your name. You should be accessing it by hostname and not IP address.

**Post uploaded to Wordpress:**

<img width="1274" height="760" alt="image" src="https://github.com/user-attachments/assets/f7ea29be-97b8-4d94-b5d3-04fb373983e9" />



























































 



