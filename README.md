# CBDAS_AWS-windows

🚀 AWS Project: Private Windows Server with Secure Access
📌 Project Title

Launching a Windows Server in a Private Subnet on AWS & Accessing It Securely from Local Machine

🧠 Overview

This project demonstrates how to build a secure cloud architecture using AWS. A Windows Server instance is deployed inside a private subnet within a Virtual Private Cloud (VPC), ensuring it is not directly accessible from the internet. Secure access is achieved using a Bastion Host (jump server) placed in a public subnet.

🏗️ Architecture
Local Machine → Bastion Host (Public Subnet) → Windows Server (Private Subnet)
<img width="864" height="732" alt="image" src="https://github.com/user-attachments/assets/fa349cfe-e048-444c-9455-544f19019e10" />
<img width="1169" height="860" alt="image" src="https://github.com/user-attachments/assets/b88c9e15-d1d7-4883-b92b-6de57bc8b7b7" />
<img width="582" height="505" alt="image" src="https://github.com/user-attachments/assets/1bc6908d-f246-4c7a-b12c-cb7782da5ba1" />
<img width="1024" height="892" alt="image" src="https://github.com/user-attachments/assets/7cf3665c-4a7a-40c3-9309-be2db24231d6" />
<img width="1022" height="520" alt="image" src="https://github.com/user-attachments/assets/14efbb4b-4246-4f3e-b9b9-8010aa1f9d94" />


⚙️ Technologies Used
AWS EC2
Amazon VPC
Internet Gateway
Route Tables
Security Groups
SSH & RDP
🔥 Key Features
Secure deployment using private subnet
No direct internet access to Windows Server
Bastion Host for controlled access
SSH tunneling for secure connection
Proper routing using Internet Gateway
🛠️ Setup Steps
1️⃣ Create VPC
CIDR: 10.0.0.0/16
2️⃣ Create Subnets
Public Subnet: 10.0.50.0/24
Private Subnet: 10.0.60.0/24
3️⃣ Create Internet Gateway
Attach to VPC
4️⃣ Configure Route Tables
Public RT → 0.0.0.0/0 → IGW
Private RT → No internet route
5️⃣ Launch EC2 Instances
Bastion Host → Public Subnet
Windows Server → Private Subnet
6️⃣ Secure Access
SSH into Bastion
Use SSH tunneling for RDP access
🔐 Connection Steps
ssh -i pem.pem -L 3389:<private-ip>:3389 ec2-user@<bastion-public-ip>

Then connect using Remote Desktop:

localhost:3389
🎯 Learning Outcomes
Understanding VPC and subnet design
Implementing secure cloud architecture
Working with Bastion Hosts
Configuring routing and networking in AWS
Secure remote access techniques
📌 Conclusion

This project highlights best practices for deploying secure cloud infrastructure by isolating resources in private subnets and enabling controlled access through a Bastion Host

👤 Author

Sajja Nikhil Harsha
