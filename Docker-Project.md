## STEP 1 — Make Project Folder

`mkdir docker-database-project`
`cd docker-database-project`

<img width="531" height="72" alt="{20BBADA7-BDE8-4FA3-8FFD-434B43CCB7DB}" src="https://github.com/user-attachments/assets/0c0c2d06-57cd-4713-9b5b-8846e5ef7857" />

## STEP 2 — Create docker-compose.yml

`nano docker-compose.yml`

Type this:

<img width="782" height="621" alt="{03931E0B-7F93-44B6-8036-8AB8DE0A0343}" src="https://github.com/user-attachments/assets/24d9c719-28f7-4f1f-ba85-422972699f36" />

## STEP 3 — Start Containers

`docker compose up -d`

<img width="1266" height="230" alt="{869346BE-4E26-4776-9CB3-BA052B151699}" src="https://github.com/user-attachments/assets/31112c0c-01e0-4a76-8e75-bfedc524ef38" />

## STEP 4 — Verify It’s Running

`docker ps`

**You should see:**

* mydb

* myadminer

<img width="1267" height="177" alt="image" src="https://github.com/user-attachments/assets/953d7317-076a-4a06-a6ca-df82c1afc2b1" />

**Also check:**

`docker volume ls`
`docker network ls`

<img width="647" height="220" alt="image" src="https://github.com/user-attachments/assets/c9e5daa5-d1ff-452c-8bf8-84eb500d8a9e" />

## STEP 5 — Get Your Docker VM IP

`ip a`

<img width="102" height="16" alt="image" src="https://github.com/user-attachments/assets/b450c90a-30eb-4bab-962c-5831a56cc6b1" />

Thats your docker ip.

## STEP 6 — Access From mgmt01 or wks01

**Open a browser and go to:**

<img width="1277" height="416" alt="image" src="https://github.com/user-attachments/assets/f8f1dec8-6227-4e53-9534-645a2552edbc" />

You will see the Adminer login screen.

## STEP 7 — Log Into Database

**Use:**

**System: MySQL**

**Server: db**

**Username: testuser**

**Password: testpassword**

**Database: testdb**

**Click Login.**

**If it logs in → SUCCESS 🎉**

<img width="1283" height="488" alt="image" src="https://github.com/user-attachments/assets/f22786d1-a9fa-4428-b558-636bb1db71c0" />

# STEP 8 — Create a Table (For Demo Video)

**Inside Adminer:**

**Click testdb**

**Create new table called students**

**Add fields:**

**id (int, primary key, auto increment)**

**name (varchar 100)**

**Save**

**Insert sample row**

**Now you can show the database working.**

<img width="1279" height="580" alt="image" src="https://github.com/user-attachments/assets/5589c6e0-79c4-45eb-ab8b-85830a69a63c" />

**1. A GitHub based build document showing all those steps you took to deploy, configure and use your dockerized application with links to your specific docker configuration files.  Provide a link.**

https://github.com/JosephMayfield/SYS-265-02-2-/blob/main/README(1).md

https://github.com/JosephMayfield/SYS-265-02-2-/blob/main/docker-compose.yml

**2.  A demo video that shows your dockerized application running and accessible via a client system like mgmt01 or wks01 ([Sample Deliverable Video](https://drive.google.com/file/d/1y0zFqpRDh5csbTMghFXnhUjj98EYAgaU/view?usp=sharing)).  Provide a Google Drive link.**

https://drive.google.com/file/d/1RrKYLHmTD79oVi0CaYRvc-LTfMtKKiYq/view?usp=sharing














