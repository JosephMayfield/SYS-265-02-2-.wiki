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

<img width="933" height="345" alt="image" src="https://github.com/user-attachments/assets/67b1f5b6-bfc3-482f-8958-68d1cd35a5d8" />

<img width="1268" height="604" alt="image" src="https://github.com/user-attachments/assets/7c715a71-867b-4f73-b1b5-9bd102ff8c72" />

Git Clone

**Deliverable 2.  Provide a screenshot similar to the one above**


<img width="553" height="147" alt="image" src="https://github.com/user-attachments/assets/77f8aa5f-d059-4acc-b204-026fbd85c2db" />

# Git on Windows

<img width="855" height="410" alt="image" src="https://github.com/user-attachments/assets/3a2f5c76-3b18-4c95-820d-56f9e8385059" />

Head to the Install Tab 

Install the Git for Windows /x64

<img width="653" height="207" alt="image" src="https://github.com/user-attachments/assets/3ce11ad4-a42f-46bd-be0b-e75340c57051" />

Open Git

The configuration is all of the default settings

<img width="594" height="461" alt="image" src="https://github.com/user-attachments/assets/a44a8c3f-3196-4b3d-a443-d6426907ded0" />

After installing Git it should be able to show up in your search bar

<img width="784" height="640" alt="image" src="https://github.com/user-attachments/assets/fe2e7568-ad1f-4763-bc2c-9e2a5386d6f1" />

Run Git Bash

This is what it should look like:

<img width="286" height="98" alt="image" src="https://github.com/user-attachments/assets/2331b59a-d18f-4f9a-81ba-f5e2f82fbce4" />

Then we are going to run the Git clone command, and make sure you are in your desktop directory

<img width="529" height="168" alt="image" src="https://github.com/user-attachments/assets/7a36983d-fa53-4649-a6a6-48d198ba4974" />

There we go!

<img width="266" height="227" alt="image" src="https://github.com/user-attachments/assets/ff083cef-9ca2-411d-891d-ff10200dffc7" />

# Modify your repo 

Create a mgmt01 directory with a README.md file with some arbitrary content.

<img width="560" height="353" alt="image" src="https://github.com/user-attachments/assets/da4e3597-7ad3-4b87-89ad-9bb008522eff" />

Then here is the rest of the commands I ran

<img width="776" height="386" alt="image" src="https://github.com/user-attachments/assets/3101c318-597b-4051-861f-28d5fe5e8ed7" />

Below when running git push it is going to have you sign in. Just use the token from earlier as a sign in because passwords wont work.

<img width="573" height="249" alt="image" src="https://github.com/user-attachments/assets/dafbf686-2059-4840-8de1-7f8fda768707" />

**Deliverable 3.  Screenshot similar to the one below**

<img width="925" height="260" alt="image" src="https://github.com/user-attachments/assets/0b2d7046-4184-41ac-ac42-1ecd88386efc" />

Now we are going to do the same thing but change it to OOPS

Putting our actual hostname in the README

<img width="519" height="109" alt="image" src="https://github.com/user-attachments/assets/cc8497a7-e569-4116-913c-80309fc699e7" />

Then I ran

<img width="758" height="469" alt="image" src="https://github.com/user-attachments/assets/66541cd1-270a-4eb5-a2e8-f94c38dbf3cc" />

Refresh your github page and then you should have oops on the README file:

<img width="932" height="337" alt="image" src="https://github.com/user-attachments/assets/963495dc-841f-48b8-bf29-733271f7723b" />

**Deliverable 4.  Re-commit with the comment, “oops”, and push.  Provide a screenshot similar to the one below.**

# Git pull

Now the local repository on docker01 is out of sync with the online version because of the push from mgmt01 that is not reflected in the local repo on docker01.  Let's sort that out.

**Deliverable 5.  Provide a screenshot similar to the one below, that shows README.md being pulled.**

<img width="598" height="325" alt="image" src="https://github.com/user-attachments/assets/300189a9-b4ea-45bd-b77f-0a5a1ae686a7" />

Install git

<img width="637" height="155" alt="image" src="https://github.com/user-attachments/assets/945af5a0-6593-45ed-808d-e24e713333fb" />

Then clone it

<img width="907" height="135" alt="image" src="https://github.com/user-attachments/assets/0a888e50-6789-45f7-915f-137d88cbf3de" />

# Part 2: Hardening SSH

Clone your tech journal to web01.  You will need to install Git.

Let's organize our local repository a bit and then push the changes up to Github.  We are going to create a few directories and a shell script called secure-ssh.sh

* Heads Up: As discussed earlier, there’s Doc Drift throughout, so please focus & proceed accordingly 

<img width="794" height="105" alt="image" src="https://github.com/user-attachments/assets/228dd40a-4cae-46b8-a8b5-894637b360e3" />

This is what is in the script:

<img width="634" height="172" alt="image" src="https://github.com/user-attachments/assets/9d9dd440-65f6-4e1c-858f-a8e357ede60d" />

Save and exit

`chmod +x ubuntu/secure-ssh.sh`

<img width="959" height="579" alt="image" src="https://github.com/user-attachments/assets/e5610d86-a1d8-4360-abd5-4bf2069783ce" />

**Deliverable 6.  Provide a screenshot that shows your submitted secure-ssh.sh file**

<img width="940" height="316" alt="image" src="https://github.com/user-attachments/assets/e40ab55c-c2ab-4150-a827-adfc649824ce" />

# RSA keypair

Create an RSA Keypair on web01, with no passphrase required.  Copy the PUBLIC key to the local repo, see the last two lines.

Head to this directory if you haven’t already done so

<img width="571" height="23" alt="image" src="https://github.com/user-attachments/assets/3888bea2-b05e-4406-b97c-993468b64a24" />

Then I ran

<img width="929" height="517" alt="image" src="https://github.com/user-attachments/assets/8ea09c7a-344a-4dc9-8257-0ca1bf446ba3" />

**Deliverable 7. Provide a screenshot similar to the one below that shows your public key on github.**

<img width="1266" height="352" alt="image" src="https://github.com/user-attachments/assets/3ad4492d-7461-4969-a33e-093541698ee0" />

`Git Pull`

Then I ran

<img width="926" height="117" alt="image" src="https://github.com/user-attachments/assets/0b7177f3-7299-4632-9c07-98c165c6c6b2" />

After this I attempted to SSH and it worked! No password was needed as well

**Deliverable 8.  Provide a screenshot, showing the passwordless login.**

<img width="807" height="662" alt="image" src="https://github.com/user-attachments/assets/f2b8dc21-9f8b-44f8-afa1-3d4fc1b68737" />

Exit out of the SSH

Then head to the secure-ssh file and edit the script

<img width="696" height="139" alt="image" src="https://github.com/user-attachments/assets/8dcbdb24-7187-4511-a1a6-151bfd152acf" />

This is the change that I made:

**Deliverable 9.  Cat the script syntax, show a test running of your script on docker01, and the passwordless ssh login from web01 (similar to above).**

<img width="873" height="401" alt="image" src="https://github.com/user-attachments/assets/cebae3b0-aa66-4dbe-b1c6-bb1a74a3b0ea" />

<img width="660" height="67" alt="image" src="https://github.com/user-attachments/assets/d8b38ffd-7a4d-4ed6-a450-ed9019b82d5a" />

**Deliverable 10.  Provide a direct link to the updated secure-ssh.sh file on github.**


[secure-ssh.sh](https://github.com/JosephMayfield/SYS-265-02-2-/blob/main/DockerProject/linux/ubuntu/secure-ssh.sh)

**Deliverable 11.  Provide a link to your tech journal.  Make sure you spend some time on reviewing/explaining what you did with git, ssh and keys. We are raising the bar on tech journal entries.  They should actually be useful, accessible and well formatted.**




























