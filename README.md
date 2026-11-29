# Highly Available 3-Tier Web Application on AWS

This project shows how to build a **highly available, fault tolerant, secure and scalable** 3-tier application on AWS.

The app has three layers:

- **Web tier**: Nginx + React (public side)
- **App tier**: Node.js backend (private side)
- **Database tier**: Amazon RDS MySQL (private side)

We use **2 Availability Zones** (`us-east-1a` and `us-east-1b`) so the application keeps running even if one zone has a problem.

> **Note:** In this project we do **not** take code from GitHub. The code is stored in an **S3 bucket**, and we copy it from S3 to the EC2 instances later.

---

## Architecture

[Architecture Diagram]<img width="1214" height="548" alt="3TierArch 0486e7150e53d305d1c2" src="https://github.com/user-attachments/assets/9975a57f-c1da-42e1-aaad-3d6eb7044314" />


Traffic flow:

```
User → Route 53 → External Load Balancer → Web Tier (Nginx) → Internal Load Balancer → App Tier (Node.js) → RDS MySQL
```

---

## AWS Services Used (13)

**Main services (11):**

| # | Service | What we use it for |
|---|---------|--------------------|
| 1 | IAM | Role and policies for EC2 |
| 2 | VPC | Network, subnets, route tables, Internet Gateway, NAT Gateways, security groups, flow logs |
| 3 | S3 | Store application code and VPC flow logs |
| 4 | EC2 | Web and app servers, AMIs, launch templates, target groups |
| 5 | RDS | MySQL database |
| 6 | Elastic Load Balancing | External and internal load balancers |
| 7 | EC2 Auto Scaling | Auto scaling groups for web and app tier |
| 8 | SNS | Email notifications |
| 9 | Route 53 | Domain name (DNS) |
| 10 | CloudWatch | CPU alarm |
| 11 | CloudTrail | Logs every action in the account |

**Supporting services (2):**

| # | Service | What we use it for |
|---|---------|--------------------|
| 12 | Systems Manager (SSM) | Connect to instances without a key pair |
| 13 | KMS | Encryption for CloudTrail logs |

---

## Step 1: Create IAM Role

First we create an IAM role for the EC2 instances. Attach these two policies:

- `AmazonS3ReadOnlyAccess`
- `AmazonSSMManagedInstanceCore`

We will use this role later in all EC2 instances and launch templates.

<img width="1627" height="343" alt="image" src="https://github.com/user-attachments/assets/9459106b-3e58-4377-baec-773d01d98c04" />


---

## Step 2: Create VPC

Create a VPC with CIDR block:

```
10.0.0.0/16
```

![VPC]<img width="1433" height="574" alt="image" src="https://github.com/user-attachments/assets/771d826b-f43a-4920-a9d8-ad7ccf0bafe3" />
<img width="1642" height="576" alt="image" src="https://github.com/user-attachments/assets/724064b7-a4fc-495c-993e-3d1add727e29" />



---

## Step 3: Create Subnets

Go to **Subnets** and click **Create subnet**. Select the VPC you created for this project and start adding subnets.

For every subnet, you need to give:

- **Subnet name** (must be different from the others)
- **Availability Zone** (pick your preferred one)
- **IPv4 subnet CIDR block**

### Zone 1 (I used `us-east-1a`)

| Subnet name | Tier | CIDR block |
|-------------|------|------------|
| web-tier-subnet1 | Web tier | 10.0.1.0/24 |
| app-tier-subnet1 | App tier | 10.0.2.0/24 |
| DB-subnet1 | DB tier | 10.0.3.0/24 |

### Zone 2 (I used `us-east-1b`)

We use 2 zones because our application must be highly available.

| Subnet name | Tier | CIDR block |
|-------------|------|------------|
| web-tier-subnet2 | Web tier | 10.0.4.0/24 |
| app-tier-subnet2 | App tier | 10.0.5.0/24 |
| DB-subnet2 | DB tier | 10.0.6.0/24 |

Click **Create subnets**.

![Subnets]<img width="1671" height="309" alt="image" src="https://github.com/user-attachments/assets/73e46061-57d8-4bf0-bfb4-68e4a0df760b" />


### Turn on Auto-assign Public IP for web subnets

The web subnets must have public IPs because they are exposed to the internet.

1. Select **web-tier-subnet1**
2. Click **Actions** → **Edit subnet settings**
3. Under **Auto-assign IP settings**, tick **Enable auto-assign public IPv4 address**
4. Click **Save**
5. Do the same for the second web subnet

![Auto-assign IP]<img width="921" height="669" alt="image" src="https://github.com/user-attachments/assets/684c2816-acb1-4aaa-858e-072148c7fb9f" />
<img width="921" height="669" alt="image" src="https://github.com/user-attachments/assets/ac4eadc7-2d91-4486-ae7e-1828d1860d2a" />



---

## Step 4: Download the Sample Code and Upload to S3

Remember: this is an **S3 deployment**, not a GitHub deployment. We will keep our code in an S3 bucket and later copy it from S3 to EC2.

1. Download the sample code zip file from GitHub (I already have it there)
2. Extract the zip file
3. Open the folder and go to **application-code**. You will see 3 folders inside it. We need all 3 in S3, so we take the whole `application-code` folder.

### Create the S3 bucket for code

1. Go to S3 and create a bucket with a **unique name**
2. Click **Upload**
3. You will see two options at the top right: **Add files** and **Add folder**. We have a full folder, not a single file, so click **Add folder**
4. Select the downloaded `application-code` folder and upload it

![S3 Code Bucket]<img width="1621" height="345" alt="image" src="https://github.com/user-attachments/assets/1f89e465-a5f1-4d18-a964-4b4c04b1d89b" />



---

## Step 5: Create S3 Bucket for VPC Flow Logs

Create one more bucket with a **unique name**. Remember this bucket name, because it is for VPC flow logs.

![S3 Flow Logs Bucket]<img width="1621" height="345" alt="image" src="https://github.com/user-attachments/assets/aca02e62-3420-409d-be58-0082b22a5be7" />

### Create the VPC Flow Log

1. Go to **VPC** and select your VPC
2. Click **Actions** → **Create flow log**
3. For **Destination**, select **Send to an Amazon S3 bucket**
4. In the **S3 bucket ARN** field, you need the ARN of the flow logs bucket:
   - Go to S3 and open the flow logs bucket
   - Click **Copy ARN** at the top
   - Paste it in the VPC page
5. Keep everything else as it is and click **Create flow log**

![VPC Flow Logs]<img width="1568" height="287" alt="image" src="https://github.com/user-attachments/assets/c7f611f3-d373-4015-9e82-eda0561cf77e" />



---

## Step 6: Internet Gateway (IGW)

1. Go to **Internet gateways** (it is part of VPC. If you cannot find it, search at the top.)
2. add name 
3. Click **Create internet gateway**
4. **Attach** it to your VPC(we can see this at top right)

![Internet Gateway]<img width="1662" height="190" alt="image" src="https://github.com/user-attachments/assets/25747bc3-5182-4583-a371-bf0dbdd0722f" />


---

## Step 7: Public Route Table (for web subnets)

1. Create a route table and select your VPC
2. Select the route table, click **Actions** → **Edit routes**
3. Click **Add route**:
   - **Destination:** `0.0.0.0/0`
   - **Target:** Internet Gateway → select the IGW you created
4. Click **Save changes**
5. Click **Actions** again → **Edit subnet associations**
6. Select the public subnets we want to expose to the internet. Here these are **web-tier-subnet1** and **web-tier-subnet2**
7. Click **Save associations**

![Public Route Table]<img width="1669" height="344" alt="image" src="https://github.com/user-attachments/assets/6669fdfd-2bdb-4148-89a4-ccf139220b82" />
<img width="1737" height="512" alt="image" src="https://github.com/user-attachments/assets/6e6ef1b4-77c1-4c78-8431-067d80a8a31f" />


---

## Step 8: NAT Gateways (NGW)

We need **2 NAT Gateways** (one in each zone) to keep the app highly available.

### NAT Gateway 1

- **Availability mode:** Zonal
- **Subnet:** web-tier-subnet1
- **Elastic IP allocation ID:** click **Allocate Elastic IP**
- Click **Create NAT gateway**

### NAT Gateway 2

Same steps, but select **web-tier-subnet2**. Everything else is the same.

![NAT Gateways] NAT-1<img width="1490" height="791" alt="image" src="https://github.com/user-attachments/assets/10a143a0-29e9-4046-85d6-9a2733033497" />
NAT-2<img width="1490" height="791" alt="image" src="https://github.com/user-attachments/assets/2abf7721-2fe9-48e1-a8a4-72a15c80c084" />
<img width="1687" height="200" alt="image" src="https://github.com/user-attachments/assets/efb0d619-1d41-4953-9707-c365b1ebb870" />



---

## Step 9: Private Route Tables (for app subnets)--> FOR THIS GO TO ROUTE TABLE ONLY 

We need a separate route table for each app subnet.

### Route table for app-tier-subnet1

1. Click **Create route table**, add a name and select the VPC
2. Click **Actions** → **Edit routes**
3. Add route:images/09-public-route-table.png)
   - **Destination:** `0.0.0.0/0`
   - **Target:** NAT Gateway 1
4. Click **Save changes**
5. Click **Actions** → **Edit subnet associations**
6. Select **app-tier-subnet1**(SELECT ONLY ONE SEE PIC I HAVE ADDED FOR REFF)
7. Save

### Route table for app-tier-subnet2

Create one more route table and do everything the same, but use **NAT Gateway 2** and **app-tier-subnet2**.

![Private Route Tables]<img width="1481" height="292" alt="image" src="https://github.com/user-attachments/assets/cabc3a68-ab45-46b6-a0da-dea38deea9c0" />
<img width="1466" height="433" alt="image" src="https://github.com/user-attachments/assets/b03e4ebe-61fb-42f5-b9e3-4bb1fae22b7e" />
<img width="1644" height="443" alt="image" src="https://github.com/user-attachments/assets/3b8e7463-72ab-4069-9cd3-89efa38fc4a2" />
<img width="1644" height="443" alt="image" src="https://github.com/user-attachments/assets/f1e7240f-3495-4680-b3d5-c0218c6cac0a" />

<img width="1644" height="193" alt="image" src="https://github.com/user-attachments/assets/528b151f-b8fc-4b62-bea0-94a3c988d83b" />

---

## Step 10: Security Groups

Go to **Security groups** and create these 5 security groups. For each one, fill the basic details (name and VPC) and add a **Name** tag so you can easily find it later.

| # | Name | Inbound rule type | Port | Source |
|---|------|-------------------|------|--------|
| 1 | external-lb-sg | HTTP | 80 | Anywhere |
| 2 | web-tier-sg | HTTP | 80 | external-lb-sg |
| 3 | internal-lb-sg | HTTP | 80 | web-tier-sg |
| 4 | app-tier-sg | Custom TCP | 4000 | internal-lb-sg |
| 5 | db-tier-sg | MySQL/Aurora | 3306 (automatic) | app-tier-sg |

images for reff
for extranla-lb-sg -<img width="1683" height="734" alt="image" src="https://github.com/user-attachments/assets/97f9063d-aa3a-4fcd-b3cd-bac419f1012b" />
for web-tier-sg <img width="1683" height="734" alt="image" src="https://github.com/user-attachments/assets/ef133ec7-39b8-48ac-bad7-42e8a03b3a39" />
for internal-lb-sg <img width="1683" height="734" alt="image" src="https://github.com/user-attachments/assets/4a50948e-05d6-4216-9b0e-c6a8bebc1943" />
for app-tier-sg <img width="1683" height="734" alt="image" src="https://github.com/user-attachments/assets/6b9e684b-323e-4bd8-a81a-1fa07743680c" />
for db-tier-sg <img width="1683" height="734" alt="image" src="https://github.com/user-attachments/assets/4f139067-d66c-4854-ac27-1d1b5d7cb79c" />

Notes:

- **app-tier-sg:** this is the app (logic) tier, the backend. Everything is managed from here. We use port **4000** because our backend runs on Node.js on port 4000. This changes from language to language. For example, Django uses 8000.
- **db-tier-sg:** when you select MySQL, the port range is filled automatically as 3306.test

![Security Groups]<img width="1671" height="301" alt="image" src="https://github.com/user-attachments/assets/0c28c28a-8b60-467b-94b9-d0b37cb7191a" />


---

## Step 11: Create the Database (RDS)

In RDS we will:

- Create a DB subnet group
- Create the RDS database
- Place it in the DB subnet group


### Create the DB subnet group

1. Go to RDS → **Subnet groups** → **Create DB subnet group**
2. Select your VPC
3. In **Add subnets**, add your 2 zones
4. In **Subnets**, add the DB subnets (DB-subnet1 and DB-subnet2)
5. Click **Create**

![DB Subnet Group]<img width="1639" height="753" alt="image" src="https://github.com/user-attachments/assets/057a7440-ecbc-4649-8f58-537db2ad2200" />
<img width="1592" height="179" alt="image" src="https://github.com/user-attachments/assets/c987fff0-0263-4e3b-8fdd-cf1724d550c8" />


### Create the database

1. Click **Create database**. You will see 3 options. Go with **Full configuration**
2. **Engine:** MySQL
3. **Availability and durability:** choose the second option. *If your account is free tier, go with a single AZ DB.*
4. **Settings:** give a proper DB name so you can find it easily
5. **Master password:** enter a password and confirm it
6. **Connectivity:**
   - Select **Don't connect to an EC2 compute resource**
   - **Public access:** No
   - **VPC security group (firewall):** Choose existing
   - In **Existing VPC security groups**, select **db-tier-sg**
7. Click **Create database**

![RDS Database]
<img width="822" height="665" alt="image" src="https://github.com/user-attachments/assets/d63ef478-f708-4707-a3cc-ab99769eb9a6" />
<img width="1624" height="193" alt="image" src="https://github.com/user-attachments/assets/33f53898-fe07-45ea-8af2-7c71f7941240" />

---

## Step 12: App Tier Overview

1. Create the app server instance and install all packages
2. Test the connection
3. Once everything is perfect, create an **AMI** (Amazon Machine Image)
4. Create a **Launch Template** using the AMI
5. Create a **Target Group**
6. Create an **Internal Load Balancer**
7. Create an **Auto Scaling Group (ASG)**

Our main purpose is a **highly available, highly fault tolerant, highly secure and highly scalable** infrastructure.

---

## Step 13: Create the App Server Test Instance

Go to EC2 and launch an instance:

- **Name:** `app-server-test`
- **OS:** Amazon Linux (you can pick any machine you want. I am using Amazon Linux.)
- **Key pair:** go with the default value (proceed without a key pair). Why? Because we use the IAM role (with Systems Manager) to access the instance, so we do not need a key pair.
- **Network settings:** click **Edit**
  - **VPC:** select  VPC
  - **Subnet:** select **app-tier-subnet** (you will see 2 subnets. Select only one for this test.)
  - **Firewall (security groups):** Select existing security group → **app-tier-sg**
- **Advanced details:**
  - **IAM instance profile:** select the IAM role you created for this project
- Click **Launch instance**

![App Server Test Instance]<img width="950" height="721" alt="image" src="https://github.com/user-attachments/assets/b462ac15-1759-4cfc-8601-ece68dd12e6d" />


Now connect to the instance.
<img width="1653" height="758" alt="image" src="https://github.com/user-attachments/assets/0c75d825-844f-45e2-a9f9-b54b015bf9f4" />

---

## Step 14: Install MySQL Client on the App Server

We will use some commands to install everything. Just paste them **one by one**.

```bash
sudo -su ec2-user
sudo wget https://dev.mysql.com/get/mysql80-community-release-el9-1.noarch.rpm
sudo dnf install mysql80-community-release-el9-1.noarch.rpm -y
sudo rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2023
sudo dnf install mysql-community-client -y
mysql --version
```

---

## Step 15: Test the Connection Between App Server and Database

Use this command:

```bash
mysql -h <RDS-Endpoint> -u <username> -p
```

Press Enter, then type your password.

**How to get the RDS endpoint:**

1. Go to RDS and select the database you created for this project
2. Under **Connectivity & security**, copy the **Endpoint**

For the username, use the name you gave when creating the database (I used `admin`).

If everything is correct, you will see something like this:

```
[ec2-user@ip-10-0-2-173 bin]$ mysql -h database3-tier.c2zogwys2uad.us-east-1.rds.amazonaws.com -u admin -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 238
Server version: 8.4.11 Source distribution

Copyright (c) 2000, 2026, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql>
```

Now type `exit`.

This shows clearly that our backend can connect to the database.



---

## Step 16: Copy the App Code from S3

Our code is in the S3 bucket. In this project we are not using Git or GitHub, so we copy the code from S3.

Run the commands one by one:

```bash
cd /home/ec2-user
```

> **!!! IMPORTANT !!!**
> Change the command below to use **your S3 bucket name**. Go to S3 and copy the name of the bucket where your code is stored.

```bash
aws s3 cp s3://<s3 bucket name>/application-code/application-code/app-tier app-tier --recursive
```

Now run `ls`. You will see the `app-tier` folder.

```bash
cd app-tier
sudo chown -R ec2-user:ec2-user /home/ec2-user/app-tier
sudo chmod -R 755 /home/ec2-user/app-tier
```

---

## Step 17: Install Node.js on the App Server

Paste these commands one by one.

```bash
#===============================
# INSTALLING NODEJS
#===============================
# REF: https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/setting-up-node-on-ec2-instance.html

curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
nvm install 16
nvm use 16
npm install -g pm2
npm install
```

If you find any vulnerabilities, run this command. If not, do not run it.

```bash
npm audit fix
```

---

## Step 18: Start the App with PM2

Use these commands to start the `index.js` file:

```bash
#===============================
# STARTING INDEX.JS FILE
#===============================
pm2 start index.js      # Start the application with PM2 (PM2 is a process manager for NodeJS)
pm2 logs                # To see logs (press Ctrl+C to exit)
pm2 startup             # Set PM2 to start on boot
sudo env PATH=$PATH:/home/ec2-user/.nvm/versions/node/v16.20.2/bin /home/ec2-user/.nvm/versions/node/v16.20.2/lib/node_modules/pm2/bin/pm2 startup systemd -u ec2-user --hp /home/ec2-user
pm2 save                # Save the current configuration
curl http://localhost:4000/health   # Health check
```



---

## Step 19: Create the AMI for the App Tier

Next we create an **AMI** for the app tier, then an **Auto Scaling Group**, and use an **Internal Load Balancer** to run app servers across multiple Availability Zones.
<img width="1653" height="758" alt="image" src="https://github.com/user-attachments/assets/1f8b0d04-5daa-473c-8cbd-e2f7f0d3bb4c" />
1. Go to the **Instances** dashboard and click on the instance
2. Check that everything is working
3. Click **Actions** → **Image and templates** → **Create image**
4. In image details, enter the basic things like name and all

![App AMI]<img width="1653" height="758" alt="image" src="https://github.com/user-attachments/assets/28cdd2fd-833b-449b-a89b-ae439354b9a2" />


---

## Step 20: Create the App Target Group

A target group is part of EC2. You can find it under **Load Balancing** in the EC2 menu.

1. Go to **Target groups** → **Create target group**
2. **Target type:** Instances
3. **Name:** `appserver-tg`
4. **Protocol:** HTTP, **Port:** 4000 (this changes by framework)
5. Select your VPC
6. Click **Next**
7. On the next page, click **Next** again
8. On the last page, click **Create target group**

After creating it, check whether the AMI is available. If not, wait. The AMI takes about **5 to 7 minutes** to be ready.

![App Target Group]<img width="1673" height="810" alt="image" src="https://github.com/user-attachments/assets/e688c82b-a5cd-46db-a4a9-3c2f04cc3071" />


---

## Step 21: Create the App Launch Template

**What is a launch template?** It is a template we use to start many EC2 instances in an Auto Scaling Group. All the instances will have the same packages, same OS and same network. With one template we can create many instances.

Go to **Launch templates** → **Create launch template**.

- **Name:** `appserver-lt` (add the basic things like name and VPC)
- **Launch template contents:**
  - Click **My AMIs**. You will see the image you created for the app server. Select it.
  - **Instance type:** select a basic one. This is a project, so use a small one.
  - **Key pair:** keep as it is
  - **Security groups:** Select existing security group → **app-tier-sg**
- **Advanced details:**
  - **IAM instance profile:** select the IAM role you created for this project
- Click **Create launch template**

> Before moving to the next step, check that the AMI is ready.

![App Launch Template]<img width="1673" height="810" alt="image" src="https://github.com/user-attachments/assets/cd6d311a-e762-4121-9e77-2ff3382dc8a2" />


---

## Step 22: Create the Internal Load Balancer

Go to **Load balancers** → **Create load balancer**.

1. Select **Application Load Balancer**
2. Fill the basic things like name and all
3. **Scheme:** Internal (the second option)
4. **Load balancer IP address type:** IPv4
5. **Network mapping:** select your VPC
6. **Availability Zones and subnets:** select both zones, and choose **app-tier-subnet1** and **app-tier-subnet2** (one in each zone)
7. **Security groups:** `internal-lb-sg`
8. **Listeners and routing:** in **Target group**, select `appserver-tg`
9. Click **Create load balancer**

![Internal Load Balancer]<img width="1078" height="855" alt="image" src="https://github.com/user-attachments/assets/9a08314a-63f1-41ec-9361-eeb2bc4b1750" />


---

## Step 23: Create the Auto Scaling Group for the App Tier

Go to **Auto Scaling** → **Create Auto Scaling group**.

1. Add the basic things: **Name** and **Launch template** (`appserver-lt`). Click **Next**.
2. **Network:** select your VPC
3. **Availability Zones and subnets:** select both app-tier subnets. Click **Next**.
4. **Load balancing:** select **Attach to an existing load balancer** (the second option)
   - Select **Choose from your load balancer target groups** (the first option)
   - In **Existing load balancer target groups**, select `appserver-tg`
   - Click **Next**
5. **Desired capacity:** `2`
6. **Scaling:**
   - Min desired capacity: `2`
   - Max desired capacity: `5`
7. **Automatic scaling:** select the second option, **Target tracking scaling policy**
8. **Instance warmup:** `30`

(Notifications are added in the next step, so come back here after you create the SNS topics.)

![App Auto Scaling Group]<img width="1089" height="815" alt="image" src="https://github.com/user-attachments/assets/0c2a90f9-dc3c-4c47-ac58-31225adf313b" />
<img width="711" height="543" alt="image" src="https://github.com/user-attachments/assets/4acdfec7-dd9d-414b-b901-8751152df6dd" />
<img width="1312" height="651" alt="image" src="https://github.com/user-attachments/assets/d775cbd5-4a2f-4d63-af35-2a3c2e69b2ba" />
<img width="1045" height="832" alt="image" src="https://github.com/user-attachments/assets/f5c6f0f3-6362-4c54-b18f-020686b2412c" />


---

## Step 24: Create SNS Topics (Notifications)

We need to create **3 SNS topics**, for 3 different use cases:

1. App server (`appserver-sns`)
2. Web server (`webserver-sns`)
3. CloudWatch (`cloudwatch-sns`)

### Steps for each topic

1. Go to SNS (open it in a different tab)
2. Click **Create topic**
3. **Type:** Standard
4. Add the topic name (for example `appserver-sns`)
5. Click **Create topic**
6. On the next page, click **Create subscription**
7. **Protocol:** Email
8. **Endpoint:** add your email (use a test email)
9. Click **Create subscription**
10. Go to your mail. A confirmation mail will come. Accept it.
11. Go back to SNS. You should see **Status: Confirmed**
12. ADD TAG WITH Name-->app-server(so that u can find ur instances easily) 

Repeat the same steps for the web server topic and the CloudWatch topic.

![SNS Topics]<img width="1346" height="442" alt="image" src="https://github.com/user-attachments/assets/36e726eb-12bf-4c65-b816-7aee9faa3372" />
<img width="1305" height="550" alt="image" src="https://github.com/user-attachments/assets/41f47209-149b-41b5-a4f6-497acec17047" />
<img width="933" height="365" alt="image" src="https://github.com/user-attachments/assets/f5d49b96-8f3f-425c-9377-bd6e8980d454" />
<img width="547" height="260" alt="image" src="https://github.com/user-attachments/assets/4ddef942-7bb6-4f80-ac1e-6d9c1c4d7f9d" />
<img width="1725" height="408" alt="image" src="https://github.com/user-attachments/assets/49288a90-9ef0-4ae6-91a9-bfbfaa46e333" />


---

## Step 25: Finish the App Auto Scaling Group

Now go back to the Auto Scaling Group setup. On the **notifications** page, add `appserver-sns` and click **Next**, then **Next** again. Finish creating it.

The Auto Scaling for `appserver-asg` is done.

![App ASG Done]<img width="1628" height="553" alt="image" src="https://github.com/user-attachments/assets/4ebdea86-491d-4b35-8ab1-b6d2efae5f62" />
<img width="1893" height="778" alt="image" src="https://github.com/user-attachments/assets/e060f2b4-6a52-4f8e-96a3-6296bd86534d" />



NOW ONCE CHECK EC2 U CAN SEE UR app-server instances will be live 
<img width="1698" height="220" alt="image" src="https://github.com/user-attachments/assets/f617f730-e253-4a08-9ccb-94e29f0b8a77" />

---

## Step 26: Create the Web Server Test Instance

Do the same steps as `app-server-test`, but we also need to change the nginx file.

First create the instance:

- **Name:** `web-server-test`
- **OS:** Amazon Linux (or any one you like)
- **Key pair:** Proceed **without** a key pair
- **Network settings:** click **Edit**
  - Select your VPC
  - **Subnet:** web-tier-subnet
  - **Security group:** `web-tier-sg`
- **Advanced details:**
  - **IAM instance profile:** select the IAM role you created for this project
- Click **Launch instance**


---

## Step 27: Update the `nginx.conf` File

Web servers need to know where to send the traffic. For that, we change the nginx file and add the DNS name of our app server load balancer.

1. Go to **Load balancers** and select the load balancer you created for the app server (the internal one)
2. Copy its **DNS name**
3. Open the `nginx.conf` file on your PC
4. Search for the proxy setting for the internal load balancer. You will see this line:

```
proxy_pass http://<Your-Internal-LoadBalancer-DNS>:80/;
```

5. Paste your internal load balancer DNS name there
6. Upload the updated file to the S3 bucket. If the old file already exists, delete it and upload the new one.

> `nginx.conf` is used on the web side. The web server needs to know which internal load balancer to send traffic to. That is why we change this file and add our app server DNS name.


---

## Step 28: Set Up the Web Server

Connect to the `web-server-test` instance and install all the dependencies. Just paste the commands below.

### Copy the web-tier code from S3

```bash
sudo -su ec2-user
cd /home/ec2-user
```

> **!!! IMPORTANT !!!**
> Change the command below to use **your S3 bucket name**.

```bash
sudo aws s3 cp s3://<YOUR-S3-BUCKET-NAME>/application-code/web-tier web-tier --recursive
sudo chown -R ec2-user:ec2-user /home/ec2-user
sudo chmod -R 755 /home/ec2-user
```

### Install Node.js (for the React library)

Copy and paste one by one:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
cd web-tier
npm install
```

Do not run this, just ignore it:

```bash
# npm audit fix
```

### Build the app for production

```bash
cd /home/ec2-user/web-tier
npm run build
```

### Install Nginx (web server)

Run the commands one by one:

```bash
sudo yum install nginx -y
cd /etc/nginx
sudo mv nginx.conf nginx-backup.conf
```

> **!!! IMPORTANT !!!**
> Change the command below to use **your S3 bucket name**.

```bash
sudo aws s3 cp s3://<YOUR-S3-BUCKET-NAME>/application-code/nginx.conf .
sudo chmod -R 755 /home/ec2-user
sudo service nginx restart
sudo chkconfig nginx on
```

Done!

![Web Server Setup]<img width="1664" height="826" alt="image" src="https://github.com/user-attachments/assets/45ddf7e1-a492-421b-9ddd-e439b2173c89" />


---

## Step 29: Test the Web Server with the Public IP

Now we connect to `web-server-test` using its public IP.

1. Go to `web-server-test`
2. At the bottom, click the **Security** tab
3. Click the security group
4. Click **Edit inbound rules** → **Add rule**
   - **Type:** HTTP
   - **Source type:** IPv4 (for example `0.0.0.0/0`)
5. Click **Save rules**
6. Open `http://<your-public-ip>` in the browser

It should work.
u can check the ur i have opened with IPv4 
<img width="1742" height="822" alt="image" src="https://github.com/user-attachments/assets/cdd0e1a3-6f5a-42dc-9854-b2a5f2f0212e" />


---

## Step 30: Web Tier – AMI, Target Group, Launch Template, Load Balancer, Auto Scaling

Now we do the same for the web server what we did for the app server:

- Create AMI
- Launch template
- Target group
- External load balancer
- Auto scaling group

### 30.1 Create the Web AMI

1. Go to **Instances** and click `web-server-test`
2. Click **Actions** → **Image and templates** → **Create image**
3. **Name:** `web-server-image`
4. Add a tag **Name**
5. Click **Create image**

Go to **Images → AMIs** and check if your image is pending or available. The AMI usually takes 5 to 6 minutes. Meanwhile, we create the target group.

![Web AMI]<img width="1742" height="822" alt="image" src="https://github.com/user-attachments/assets/78634cae-7348-45b7-a472-d328c21c4b6f" />


### 30.2 Create the Web Target Group

1. Go to **Load Balancing** → **Target groups** → **Create target group**
2. **Target type:** Instances (the first option)
3. **Target group name:** `web-server-tg` (I used this name, you can use any name)
4. Select your VPC
5. In **Health checks**, click **Advanced health check settings**:
   - **Healthy threshold:** 2
   - **Unhealthy threshold:** 2
   - **Timeout:** 4
   - **Interval:** 5
6. Click **Next** two times
7. At last, click **Create target group**

![Web Target Group]<img width="1742" height="822" alt="image" src="https://github.com/user-attachments/assets/9f594a67-50ec-4325-bac9-2215e72cc3de" />


### 30.3 Create the Web Launch Template

1. Go to **Launch templates** → **Create launch template**
2. Add the basic things like name: `web-server-LT`
3. **Application and OS Images (Amazon Machine Image):** click **My AMIs** and select `web-server-image`
4. **Instance type:** use a basic one
5. **Key pair:** not needed, because we use IAM
6. **Network settings → Subnet:** select web-tier-subnet
7. **Firewall (security groups):** Select existing security group → `web-tier-sg`
8. **Advanced details → IAM instance profile:** select the IAM role you created for this project
9. Click **Create launch template**

![Web Launch Template]<img width="863" height="367" alt="image" src="https://github.com/user-attachments/assets/31ada68f-139a-4e18-bb81-8d4e853791d9" />
<img width="852" height="796" alt="image" src="https://github.com/user-attachments/assets/a39dcae4-f306-4c6e-a099-078b6888b635" />
<img width="1663" height="794" alt="image" src="https://github.com/user-attachments/assets/4d1d7892-541b-4864-a668-ec6492b14492" />


### 30.4 Create the External Load Balancer

This load balancer is exposed to the internet.

1. Go to **Load Balancing** → **Load balancers** → **Create load balancer**
2. Select **Application Load Balancer**
3. **Name:** `web-server-lb`
4. **Scheme:** Internet-facing
5. **Network mapping:** select your VPC
6. **Availability Zones and subnets:** select both, and choose **web-tier-subnet1** and **web-tier-subnet2**
7. **Security groups:** `external-lb-sg` (because this one is exposed to the internet)
8. **Listeners and routing → Target group:** select `web-server-tg`
9. Click **Create load balancer**

![External Load Balancer]<img width="1663" height="794" alt="image" src="https://github.com/user-attachments/assets/c813ca61-7e75-48cd-8f7e-8ec286a74bbc" />
<img width="1079" height="869" alt="image" src="https://github.com/user-attachments/assets/9adf5067-1026-4725-8215-2d68028f4aa9" />


### 30.5 Create the Web Auto Scaling Group

1. Go to **Auto Scaling** → **Create Auto Scaling group**
2. **Name:** `web-server-asg`
3. **Launch template:** `web-server-LT`
4. Click **Next**
5. Select your VPC
6. **Availability Zones and subnets:** select both web subnets (1 and 2)
7. Click **Next**
8. **Load balancing:** select the second option, **Attach to an existing load balancer**
   - Select the first option, **Choose from your load balancer target groups**
   - **Existing load balancer target groups:** select `web-server-tg`
9. Click **Next**
10. **Desired capacity:** `2`
11. **Scaling:**
    - Min desired capacity: `2`
    - Max desired capacity: `5`
12. Click **Next**
13. **Add notification:** SNS topic `webserver-sns`
14. **Add tag:** Key `Name`, Value `web-server` (so you can recognize which one is which)
15. Create the Auto Scaling group

![Web Auto Scaling Group]<img width="1664" height="826" alt="image" src="https://github.com/user-attachments/assets/74027331-52c6-4982-9b51-d1b6f2011062" />
<img width="1273" height="761" alt="image" src="https://github.com/user-attachments/assets/f8981ea4-2fda-4828-9f8d-6e8991e0d1d0" />
<img width="1280" height="664" alt="image" src="https://github.com/user-attachments/assets/6cdf3a56-425a-4ab2-9515-601c3881d369" />
<img width="1276" height="593" alt="image" src="https://github.com/user-attachments/assets/a5644fdd-3547-4ca0-9070-fb25d5b021a0" />
<img width="1276" height="593" alt="image" src="https://github.com/user-attachments/assets/f4abd075-9699-4b56-b2ca-1175f93ea0a6" />
<img width="1276" height="593" alt="image" src="https://github.com/user-attachments/assets/4f0bdb4b-9d90-470c-9f33-3c433c1d9afe" />
<img width="1725" height="858" alt="image" src="https://github.com/user-attachments/assets/9d18eba1-0498-4d76-b960-34dc2e1b962c" />


---

## Step 31: Test with the Load Balancer DNS

1. Go to **Load balancers** and select `web-server-lb`
2. Copy the **DNS name**
3. Paste it in Chrome: `http://<your-dns-name>`

![Load Balancer DNS Test]<img width="1725" height="858" alt="image" src="https://github.com/user-attachments/assets/7d6a2c0c-a0f4-4267-b124-6227e1522d8b" />
<img width="1836" height="254" alt="image" src="https://github.com/user-attachments/assets/27a24308-73ea-4026-bb3f-e0c7f2d4bc59" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/13903fa9-dab6-4968-9335-7d0ac0fd65ce" />


The DNS name is long and complex, so we use Route 53 to make it simple.

---

## Step 32: Route 53 (Domain Name)

> To use Route 53, you must register the domain or own a domain. Otherwise you cannot access the app with a domain name.

### Create a hosted zone

1. Go to **Route 53** → **Create hosted zone**
2. **Domain name:** use a simple name, like your name and something. I am using `okomk.com`
3. Keep everything else as it is
4. Add a tag if you want. I am using Key `Name` and Value the same as my domain name
5. Click **Create hosted zone**

![Hosted Zone]<img width="1366" height="438" alt="image" src="https://github.com/user-attachments/assets/200936a9-bc90-41d5-88d2-f539b27ef828" />



### Create a record

1. Click **Create record** (Quick create record)
2. **Record name:** `www`
3. **Record type:** the first one, **A – Routes traffic to an IPv4 address and some AWS resources**
4. Turn on **Alias**
5. **Route traffic to:** choose **Alias to Application and Classic Load Balancer**
6. **Region:** I am using US East (N. Virginia)
7. **Load balancer:** choose `web-server-lb` (the dualstack one). Do **not** choose the internal `app-server` load balancer.
8. Click **Create record**

![Route 53 Record] <img width="1360" height="587" alt="image" src="https://github.com/user-attachments/assets/de761d2e-a842-466c-9f21-34d1b4640405" />


---

## Step 33: CloudWatch Alarm

1. Go to **CloudWatch** → **Alarms** → **Create alarm**
2. **Specify metric and conditions** → **Select metric**
3. Select **EC2** → **Per-Instance Metrics**
4. Search for `CPUUtilization`, select one **web-server** instance, and click **Next**
5. **Conditions:** set the threshold to **50%**, then click **Next**
6. **Configure actions → Notifications:** add the `cloudwatch-sns` topic
7. Add the basic things and click **Next**
8. **Alarm name:** `web-server-alarm`
9. Click **Next**, then **Create alarm**

![CloudWatch Alarm]<img width="1685" height="468" alt="image" src="https://github.com/user-attachments/assets/ebfa782d-67d3-4fca-af63-aa917dbba671" />
<img width="1816" height="652" alt="image" src="https://github.com/user-attachments/assets/96178b17-d9cb-4d96-aef0-f021670ddc3a" />
<img width="1816" height="652" alt="image" src="https://github.com/user-attachments/assets/82de662f-8c9d-4fe5-b9de-9db5543afbd1" />
<img width="1816" height="652" alt="image" src="https://github.com/user-attachments/assets/ea685e4a-3013-4c23-9fce-ce07c99007e2" />
<img width="1816" height="652" alt="image" src="https://github.com/user-attachments/assets/55527dba-eb9b-4c30-a4ef-8fdaa42b867b" />
<img width="1226" height="670" alt="image" src="https://github.com/user-attachments/assets/86424908-68ed-45eb-881d-4a7c4653c736" />
<img width="650" height="406" alt="image" src="https://github.com/user-attachments/assets/92a00243-47d3-43a4-94e9-aec0bd799c2a" />
<img width="1678" height="289" alt="image" src="https://github.com/user-attachments/assets/957e5fa9-c1f7-4950-a1a7-5ba494ee67ee" />


---

## Step 34: CloudTrail

CloudTrail continuously logs every action taken in your cloud environment, so you can see **who did what, when, and from where**.

1. Go to **CloudTrail** and click **Create trail**
2. **Trail name:** `3tire-app-logs`
3. **Storage location:** click **Create new S3 bucket**
4. **AWS KMS alias:** use `s3`
5. Click **Next**, then **Next** again
6. Click **Create trail**

![CloudTrail]<img width="1736" height="282" alt="image" src="https://github.com/user-attachments/assets/8a49d3ad-9aaf-46ee-8939-27e7edb1ee35" />


---

## Done!

Your entire **3-tier application** is ready.


u can see the url we have opned with www.okomk.com
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0ee5e742-bc04-4afa-8e00-d0bd599f5cd1" />





