# PostInflux - Bulk Email Management System

## Project Overview

PostInflux is a comprehensive desktop application developed in Java for sending bulk emails. It was created as an Innovative Product Development project for a Bachelor of Technology in Information Technology. The system is designed to save time and streamline communication for organizations, colleges, and businesses by allowing them to send emails to a large number of registered contacts simultaneously.

##  Project Structure
Post_Influx/
├──  Paper.pdf # Project documentation and report
├──  codes/ # Source code directory
│ ├── main.java # Application entry point
│ ├── Entry1.java # Main dashboard and navigation
│ ├── Reg1.java # User registration handler
│ ├── Smsg.java # Same message bulk email sender
│ └── Dmsg.java # Different messages handler
├──  images/ # Application images and icons
│ ├── img1.jpg # Application icon
│ ├── img3.jpg # Background images
│ ├── img4.png # UI elements
│ ├── img8.jpg # Header images
│ ├── img10.jpg # Registration form backgrounds
│ ├── img11.1.jpg # Dmsg page background
│ └── img12.2.jpg # Smsg page background
├──  jar files/ # Required Java libraries
│ ├── mysql-connector-j-8.0.31.jar # MySQL database connector
│ ├── javax.mail.jar # Java Mail API
│ ├── activation-1.1.1.jar # JavaBeans Activation Framework
│ └── jgoodies-forms-1.8.0.jar # Swing layout manager
└──  output screenshots/ # Application screenshots and demo images


## 🚀 Features

*   **User Registration & Management:** Register new contacts with details (Name, Phone, Email, Branch) stored in a MySQL database.
*   **Bulk Email Sending:**
    *   **SMSG (Same Message):** Send a single, uniform message to all registered contacts at once.
    *   **DMSG (Different Messages):** Save and send personalized messages to specific email addresses.
*   **SMTP Integration:** Utilizes the SMTP protocol (specifically Gmail's SMTP server) for reliable email delivery.
*   **Intuitive GUI:** A user-friendly interface built with Java Swing for easy navigation.
*   **Database Logging:** Maintains a record of all registered users and saved messages for future use.

## 🛠️ Technology Stack

*   **Frontend:** Java, Swing (GUI)
*   **Backend:** Java Mail API, SMTP Protocol
*   **Database:** MySQL
*   **IDE:** Eclipse
*   **Version Control:** Git

## 📋 Prerequisites

Before running this project, ensure you have the following installed:

1.  **Java Development Kit (JDK) 8** or later
2.  **MySQL Server** 
3.  **Eclipse IDE** (or any preferred Java IDE)
4.  A **Gmail account** for SMTP configuration

## ⚙️ Installation & Setup

### 1. Database Configuration

```sql
-- Create database
CREATE DATABASE arasp;

-- Create register table
CREATE TABLE register (
    id INT AUTO_INCREMENT PRIMARY KEY,
    Name VARCHAR(255),
    Phone VARCHAR(15),
    Email VARCHAR(255),
    Branch VARCHAR(100)
);

-- Create message table for DMSG functionality
CREATE TABLE message (
    id INT AUTO_INCREMENT PRIMARY KEY,
    Email VARCHAR(255),
    Message TEXT
);

2. Project Setup in Eclipse
Create a new Java project in Eclipse

Import source files: Copy all files from codes/ directory into your src/ folder

Add JAR libraries: Right-click project → Build Path → Configure Build Path → Add External JARs

Select all JAR files from the jar files/ directory

Add images to classpath: Copy the images/ folder into your project root

3. Configuration Updates
Update database credentials in the source files (Reg1.java, Smsg.java, Dmsg.java):
final String username = "your_email@gmail.com";
final String password = "your_app_password";  // Use Gmail App Password

## How to Run
1.Start MySQL service

2.Run the application:
# From Eclipse: Run main.java
# Or compile and run from terminal:
javac -cp ".:./jar_files/*" codes/main.java
java -cp ".:./jar_files/*" codes.main

3.Application Flow:

Start with main dashboard (Entry1.java)

Register users through Reg1.java

Send bulk emails via Smsg.java

Send personalized emails via Dmsg.java

##  Gmail Setup for SMTP
Enable 2-Factor Authentication on your Gmail account

Generate an App Password:

Go to Google Account → Security → 2-Step Verification → App passwords

Generate password for "Mail"

Use this 16-character password in the code

## File Descriptions
Source Code Files
main.java - Application entry point, launches the main frame

Entry1.java - Main navigation dashboard with registration, SMSG, and DMSG options

Reg1.java - Handles user registration and database insertion

Smsg.java - Manages sending uniform messages to all contacts

Dmsg.java - Handles personalized messaging with save/send functionality

Required Libraries
mysql-connector-j-8.0.31.jar - MySQL JDBC driver

javax.mail.jar & activation-1.1.1.jar - Email functionality

jgoodies-forms-1.8.0.jar - Enhanced Swing layout management

 Contributors
This project was developed by:

K. Spandana
G. Archana
K. Rashmika (20RH1A1276)
Under the guidance of Dr. B. Subba Reddy, HOD, IT at Malla Reddy Engineering College for Women.

📚 Academic Information
This project was submitted in partial fulfillment of the requirements for the degree of Bachelor of Technology in Information Technology at Malla Reddy Engineering College for Women (Autonomous), Secunderabad, Telangana, during the academic year 2022-2023.

📄 License
This project is for academic purposes.