# Linux User & Security Management Project
---

## Introduction

To create, manage, and secure Linux users and groups, control access using permissions, sudo, password policies, and audit logs just like in a real production server.


## Project Structure

/company

├── dev

├── tester

├── devopler

### Launch EC2-instance
![](./IMG/ec2.png)
### STEP 1: Create Groups
```
sudo groupadd dev
sudo groupadd tester
sudo groupadd devopler
```
![](./IMG/addgroup.png)
### STEP 2: Create Users & Assign Groups
 ```
sudo passwd sarvesh
sudo passwd yash
sudo passwd ajit
```
### STEP 3: Create Directory Structure
```
sudo mkdir -p /company/dev
sudo mkdir -p /company/test
sudo mkdir -p /company/devopler
```
![](./IMG/addgroup.png)

- Assign ownership
```
sudo chown /company/dev
sudo chown /company/test
sudo chown /company/devopler
```
- Set permissions
 1. read = r - 4     
 2. write = w - 2
 3. excute = x - 1 
 4. other = o
 
 - example
``` 
chmod 7    7   0 file_name
      |    |    |
    user group other
```
```
sudo chmod 770 /company/dev
sudo chmod 770 /company/test
sudo chmod 770 /company/devopler
```
![](./IMG/change-owner.png)
---
1. user = u
2. group = g
3. other = o

### STEP 4: Test Permissions

- Switch users and test access.

```
 su - sarvesh

 cd /company/dev # allow
 cd /company/test # denied
```
![](./IMG/switch-user.png)
### STEP 6: Password Policy (Security)
```
sudo nano /etc/login.defs
```
- update:
```
PASS_MAX_DAYS 90
PASS_MIN_DAYS 7
PASS_WARN_AGE 14
```
- Apply to user:
```
sudo change -l sarvesh
```
### STEP 7: Disable Root SSH Login
- Edit SSH config
```
sudo nano /etc/ssh/sshd_config
```
![](./IMG/login.defs.png)
- Change
```
PermitRootLogin no
PasswordAuthentication yes
```
- Restart SSH:
```
sudo systemctl restart sshd
```
### STEP 8: Enable Audit Logs
```
sudo yum install nginx -y  #amazon linux
```
![](./IMG/installnginx.png)
- Track user creation:
```
sudo auditctl -w /etc/passwd -p wa -k user_changes
```
- example
``` 
sudo auditctl -w /etc/passwd -p wa -k sarvesh
```
- Check logs:
```
sudo ausearch -k sarvesh
```
### STEP 10: Delete Users Safely
```
sudo userdel -r sarvesh
```
![](./IMG/output.png)






