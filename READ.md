# Active Directory: Installation and Configuration on Windows Server 2022 (UTM Virtual Machine)

## 📌 Overview
This project demonstrates the installation and configuration of Active Directory Domain Services (AD DS) on a Windows Server 2022 virtual machine. It highlights my ability to deploy and configure a domain controller within a lab environment.

---

## 🎯 Scenario
Set up a Windows Server 2022 virtual machine as a domain controller by installing and configuring Active Directory Domain Services.

---

## 🧠 Step 1: Launching Add Roles and Features Wizard
- Navigated to **Server Manager**
- Selected **Manage > Add Roles and Features**
- Proceeded through the **Before You Begin** page
- Selected **Role-based or feature-based installation**
- Chose the target server
- Selected **Active Directory Domain Services (AD DS)**

<img width="1199" height="803" alt="Screenshot" src="https://github.com/user-attachments/assets/224d664b-7551-442d-acbd-ef07e83d1d36" />

*Caption: Selecting Active Directory Domain Services role.*

---

## 🧠 Step 2: Installing Active Directory Domain Services
- Continued through the wizard with default settings
- Reached the **Confirmation** page
- Clicked **Install** to begin installation

<img width="1166" height="819" alt="Screenshot" src="https://github.com/user-attachments/assets/e7995ab8-a682-4de0-8228-ade60f0c4633" />

*Caption: AD DS installation in progress.*

---

## 🧠 Step 3: Promoting Server to Domain Controller
- Selected **Promote this server to a domain controller**
- Chose **Add a new forest**
- Entered domain name: **directterm.local**

<img width="1254" height="819" alt="Screenshot" src="https://github.com/user-attachments/assets/76369050-4dc7-4889-9036-07db40b84c2f" />

*Caption: Configuring new forest and domain name.*

---

## 🧠 Step 4: Configuring Domain Controller Options
- Set Directory Services Restore Mode (DSRM) password
- Selected functional levels:
  - Forest functional level: **Windows Server 2016**
  - Domain functional level: **Windows Server 2016**

<img width="1110" height="807" alt="Screenshot" src="https://github.com/user-attachments/assets/e056e2b5-8dd0-41c2-a298-4c71085c1eb0" />

*Caption: Configuring domain controller options and security settings.*

---

## 🧠 Step 5: Prerequisites Check and Installation
- Completed configuration steps
- Ran **Prerequisites Check**
- Verified all requirements passed
- Clicked **Install**
- Server automatically rebooted after installation

<img width="1223" height="812" alt="Screenshot" src="https://github.com/user-attachments/assets/061c8723-8ff0-4306-aef5-84eaf8c85115" />

*Caption: Prerequisites check completed successfully before deployment.*

---

## 🚀 Tools Used
- UTM Virtual Machine
- Windows Server 2022
