# Software Requrements Specification (SRS)- [Hospital-Management-System]

## Introduction

### 1.1 Purpose

[To develop a computerized system that automates hospital activities such as patient registration, appointment booking, diagnosis, prescriptions and medical record management.]

### 1.2 Scope

[The scope of the Hospital Management System covers the computerization of hospital activities, including patient registration, appointment scheduling, doctor and nurse management, medical records, diagnosis, prescriptions and report generation. The system will provide secure access to authorized users. However, it will not cover ambulance tracking, online video consultations, AI-based diagnosis, robotic surgery or medicine delivery.]

## 2. Overall Description

### 2.1 User Characteritics

-[Administrator]: [The administrator is responsible for managing and controlling the Hospital Management System. The administrator oversees user accounts, manages doctors and nurses, monitors patient records and appointments, and ensures the smooth operation of the system.]

-[Medical Staff (Doctors and Nurses)]: [Medical staff are responsible for providing healthcare services and managing patients' medical information. Doctors can access patient records, examine patients, record diagnoses and prescribe medications, while nurses assist in patient care, monitor patients' conditions and update relevant medical records.]

### 2.2 Constraints

[Requires a computer or compatible device.
Requires internet access when hosted online.
Depends on MySQL/MariaDB.
Requires authorized login credentials.
Supports modern web browsers.]

## 3. Functional Requirements

ID|Requirement|Priority

|FR-1|The system shall allow patients to register and create accounts.|High|
|FR-2|The system shall allow patients to book, view and cancel appointments.|High|
|FR-3|The system shall allow doctors to record patient diagnoses.|High|
FR-4|The system shall allow doctors to prescribe medications to patients.|High|
||FR-5|The system shall allow administrators to manage users, doctors, nurses and patient records.|High|

## 4. Non-Functional Requirements

|ID|Requirement|Category|

NFR-1|The system shall protect patient information through secure login and role-based access control.|Security|
NFR-2|The system shall respond to normal user requests within 5 seconds under expected operating conditions|Performance|

## 5. External Interface Requirements

-**User interface.** [
Login and registration pages.
Administrator, doctor, nurse and patient dashboards.
Appointment and medical record pages.
Simple, responsive and user-friendly design.]

-**Hardware.** [
Desktop or laptop.
Smartphone or tablet.
Server computer.
Keyboard and mouse.
Internet router.
]

-**Software** [
Database: MySQL or MariaDB will be used to store, manage and retrieve hospital information, including patient records, appointments, diagnoses and prescriptions.

Web Browser: The system will be accessed through modern web browsers such as Google Chrome, Mozilla Firefox and Microsoft Edge.
]


