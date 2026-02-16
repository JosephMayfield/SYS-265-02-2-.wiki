# Git + Linux SSH Script

<img width="623" height="70" alt="image" src="https://github.com/user-attachments/assets/68fdf474-ac0a-41f9-ac10-8b0438f3dee3" />

You should already have a git repository, though it may only contain your tech journal wiki. You will add configurations, source files and scripts to your repository to make it far more useful in this class and beyond.

<img width="624" height="90" alt="image" src="https://github.com/user-attachments/assets/4f5d88a8-f4ab-4a77-8cb8-6225d3e00cfe" />

# Part 1.  GIT

**Install git on docker01**

If you haven't done so already, install git on docker01.

<img width="909" height="622" alt="image" src="https://github.com/user-attachments/assets/a20d643b-09ed-4fd9-9d42-cfb730466edb" />

**The clone**

`Git clone https://github.com/JosephMayfield/SYS-265-02-2-`

The following screenshot shows gmcyber's private repo being pulled down to docker01.

<img width="624" height="50" alt="image" src="https://github.com/user-attachments/assets/b6153f98-0ffb-497d-8f97-22fefe9feca0" />

<img width="712" height="96" alt="image" src="https://github.com/user-attachments/assets/4000745d-ccbb-47aa-89f4-652a393c1707" />

The reason that it says that it is an empty repository is because there is no code in my repo.

I installed the tree command because I would need it later

`sudo apt install tree`

cd into your gir repository

<img width="460" height="32" alt="image" src="https://github.com/user-attachments/assets/09f6a3e8-a454-4f61-b44d-a8f8ba3b23b0" />

When I run tree this is what it shows

<img width="373" height="98" alt="image" src="https://github.com/user-attachments/assets/499abb60-aff8-4309-aab8-966b63a666d5" />

We are going to add this structure:

### Create a directory structure 

If you haven't done so already, create a directory structure within your local repository that is organized to capture your configuration information.

<img width="388" height="49" alt="image" src="https://github.com/user-attachments/assets/2a9709c2-697f-4102-8598-aa5536079cff" />

I have nothing in there so lets add a couple of things

**type these commands:**

`mkdir -p DockerProject/nginx`

`touch DockerProject/docker-compose.yml`

`touch DockerProject/nginx/Dockerfile`

`touch DockerProject/nginx/nginx.conf`

<img width="499" height="182" alt="image" src="https://github.com/user-attachments/assets/6d5d97a8-acd6-4f07-9169-d0cf1cde677b" />

It should say 2 directories not 3, but overall this is what the structure should now look like.

`Cd DockerProject`

<img width="818" height="292" alt="image" src="https://github.com/user-attachments/assets/c953717c-cdf4-4be2-a19a-65b33ab7ae7a" />

**Then**

<img width="935" height="464" alt="image" src="https://github.com/user-attachments/assets/94e1bc77-0594-47a6-a5c7-f92e85035607" />

IT WILL SHOW THIS. CONTINUE TO MORE OF MY NOTES FOR THE FIX TO THIS^

Error

In order to fix this issue head to your github and then go to your settings

<img width="1275" height="660" alt="image" src="https://github.com/user-attachments/assets/d0c897b3-dd0c-4dcf-8197-45dba7fb12b1" />

Scroll down and click on Developer settings

<img width="1279" height="684" alt="image" src="https://github.com/user-attachments/assets/a05cbd5e-24db-47a6-a9e9-098212b2b4b1" />

Then click Personal access tokens

<img width="1275" height="577" alt="image" src="https://github.com/user-attachments/assets/fcd0a176-ff3d-4512-8419-404900a4b9f1" />

Afterwards hit Classic Token

<img width="1277" height="539" alt="image" src="https://github.com/user-attachments/assets/ba4d35bb-d9ff-4b00-9684-5432782ccc26" />

Then generate a new token

<img width="1278" height="483" alt="image" src="https://github.com/user-attachments/assets/a782dca0-d061-4c24-aa01-4a16d8d9cfd0" />

Then below select ‘Generate new token (class)’

<img width="1279" height="509" alt="image" src="https://github.com/user-attachments/assets/677d34e4-08d9-4f45-b818-8c88b3131a5e" />

Then you should be here

<img width="1275" height="846" alt="image" src="https://github.com/user-attachments/assets/91268d17-2c4e-447a-b62b-a0e1bffc294b" />

I named it and gave it permissions for everything just in case I needed it

<img width="1278" height="563" alt="image" src="https://github.com/user-attachments/assets/c83e3fac-bcac-4034-acca-4f352fa57d03" />

After that scroll down to the very bottom

<img width="765" height="94" alt="image" src="https://github.com/user-attachments/assets/1d3460f2-fc3e-4f13-82e3-0eff9809d596" />

Generate the Token

<img width="766" height="95" alt="image" src="https://github.com/user-attachments/assets/8b21f18b-3171-47a1-a63e-e524d4b92f76" />

This is the token: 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

I SSH’d into the Docker host through MGMT01 so I could copy the token and use it as the password in PowerShell for the sign-in. Let’s try this again.

<img width="979" height="431" alt="image" src="https://github.com/user-attachments/assets/e7235979-af48-4cb6-b046-57ed92bab464" />

**Deliverable 1.  A screenshot similar to the following that shows the configuration files (not your wiki) added to your github site.  Note how the README.md is displayed**


























