# Lost and Found Management System (CS383)

A centralized web-based platform designed for Qassim University members to efficiently report, search, and retrieve lost or found items.

## 📌 Project Overview
The system provides a structured interface to organize lost item records while integrating with university services for secure communication and identity verification.

## ✨ Key Features
* **Multi-Language Support:** Fully functional in both Arabic and English.
* **Dark Mode:** User interface supports a dark mode feature for better accessibility.
* **University Integration:** Connects with university SSO (CAS/LDAP) for secure user login.
* **Matching Engine:** Automatically matches reports based on description, location, and date.
* **Real-time Notifications:** Sends alerts via email and SMS when a match is found.

## 🏗️ Technical Architecture
The system follows a **Layered Client-Server Architecture**:
* **Frontend:** Built with React.js for a responsive and flexible interface.
* **Backend:** Node.js handles business logic and asynchronous operations.
* **Database:** Relational database (PostgreSQL/MySQL) for structured data storage.

## 📊 Database Schema
The database consists of five core tables to manage the system flow:
1. **Users:** Stores university credentials and roles (Student/Admin).
2. **Colleges:** Maps items to specific university departments.
3. **Lost_items:** Detailed records of missing items.
4. **Found_items:** Records of items discovered on campus.
5. **Notifications:** Logs for communication sent to users.

## 👥 Prepared By
* Alanoud Almazrua
* Razan Alomari
* Rahaf Alharbi
* Aryam Almutairi
* Wajd Alharbi
