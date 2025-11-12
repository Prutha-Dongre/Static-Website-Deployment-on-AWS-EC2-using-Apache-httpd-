# 🌐 Static Website Deployment on AWS EC2 using Apache (httpd)

This project demonstrates how to deploy a **own static website folder** on an **Amazon EC2 instance** using the **Apache HTTP server (httpd)** on Amazon Linux. <br>In this setup, the website returns the **login page** when the EC2 public IP is accessed in the browser.

---

## ➤ Project Overview
- Deployed a static website directory on **AWS EC2**.
- Used **Amazon Linux** as the operating system.
- Configured **Apache HTTP server (httpd)** to serve the website.
- Changed Apache default behavior to load `login.html`.
- Website accessible via EC2 public IP address.

---

## ➤ Steps to Deploy

### ✔ STEP 1️:- Launch an EC2 Instance
- OS: **Amazon Linux**
- Instance type: `t3.micro` (Free tier eligible)

  ![Launch an EC2 Instance](1.png)

---
### ✔ STEP 2:- Allow Security group: 
  Allow **SSH (22)** and **HTTP (80)** inbound rules
 ![Allow Security group](2.png)

### ✔ STEP 3:- Connect to EC2 Instance
```bash
ssh -i "your-key.pem" ec2-user@<your-ec2-public-ip>
```
![Connect to EC2 Instance](3.png)

---
### ✔ STEP 4:- Update Packages and Install Apache (httpd)
```bash
sudo yum update -y
sudo yum install -y httpd
```
![Update Packages and Install Apache (httpd)](4.png)

---

### ✔ STEP 5:- Start, Enable and check status of Apache
```bash
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
```
![Start and Enable and check status of Apache](5.png)

---
### ✔ STEP 6:- Create Project Folder
Go to default path of httpd on Amazon Linux and created self project folder "instagram"
```bash
cd /var/www/html/
sudo mkdir instagram
```
![Create Project Folder](6.png)

---
### ✔ STEP 7:- Create Example Pages
Make 2 pages for example i.e index.html and login.html inside instagram directory.
```bash
- cd instagram
- sudo vim index.html
(This is the index page of instagram static website)

- sudo vim login.html
(Welcome, This is LOGIN PAGE of instagram static website)
```
![Make 2 pages for example](7.png)

---
### ✔ STEP 8:- Update httpd Config File
Edit the config file to change default behaviour i.e website should return login page
![Edit the config file](8.png)
- Change root path inside httpd.conf file
```
DocumentRoot "/var/www/html/instagram"
```

- Change page inside httpd.conf file
```
<IfModule dir_module>
    DirectoryIndex login.html
</IfModule>
```
- Restart Apache after changes:
``` 
sudo systemctl restart httpd
```

---
### ✔ STEP 9:- Verify Website
Copy the Public IP address of EC2 instance and hit in the browser.
It should return the login page.
![Verify Website](9.png)

---
## ➤ Built With
- AWS EC2
- Amazon Linux
- Apache HTTP Web-Server (httpd)
- Static Website (HTML)

## ➤ Summary
Through this project, I learned how to deploy and configure Apache Web-server on Amazon Linux EC2.  
I practiced customizing Apache (httpd) by changing its document root and default landing page, gaining a deeper understanding of web server configuration.
