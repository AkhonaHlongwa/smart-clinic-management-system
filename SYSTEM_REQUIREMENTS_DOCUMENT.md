# System Requirements Document (SRD)

# Smart Clinic Management System

# 1. Introduction

## 1.1 Purpose
The purpose of this document is to define the functional and non-functional requirements for the Smart Clinic Management System.

## 1.2 Scope
The system will manage patients, appointments, doctors, prescriptions, reports, notifications, and clinic administration.

# 2. Functional Requirements

## FR1 — User Authentication
The system shall allow users to securely log into the platform using username and password credentials.

### Acceptance Criteria
- Invalid credentials shall display an error message.
- Passwords shall be encrypted.

---

## FR2 — Patient Registration
The system shall allow receptionists to register new patients.

### Acceptance Criteria
- Mandatory patient information must be validated.
- Duplicate patient records shall not be allowed.

---

## FR3 — Appointment Scheduling
The system shall allow appointments to be scheduled, updated, or cancelled.

### Acceptance Criteria
- Appointment conflicts shall be prevented.
- Notifications shall be sent after booking.

---

## FR4 — Medical Record Management
The system shall allow doctors to create and update patient medical records.

### Acceptance Criteria
- Only authorized doctors can modify records.
- Medical history shall be preserved.

---

## FR5 — Prescription Management
The system shall allow doctors to create prescriptions.

### Acceptance Criteria
- Prescriptions must be linked to patients.
- Pharmacists shall view prescriptions in real time.

---

## FR6 — Notification System
The system shall send appointment reminders to patients.

### Acceptance Criteria
- SMS or email notifications shall be supported.
- Notifications shall be sent 24 hours before appointments.

---

## FR7 — Reporting System
The system shall generate operational and medical reports.

### Acceptance Criteria
- Reports shall export to PDF.
- Reports shall include filtering options.

---

## FR8 — Search Functionality
The system shall allow searching for patients and appointments.

### Acceptance Criteria
- Search results shall appear within 2 seconds.
- Search shall support partial matches.

---

## FR9 — Role-Based Access Control
The system shall restrict access based on user roles.

### Acceptance Criteria
- Patients cannot access administrative features.
- Unauthorized actions shall be blocked.

---

## FR10 — Billing Management
The system shall generate invoices for patient services.

### Acceptance Criteria
- Billing totals shall calculate automatically.
- Payment history shall be stored.

---

## FR11 — Dashboard Analytics
The system shall provide dashboards for clinic administrators.

### Acceptance Criteria
- Charts and statistics shall update in real time.
- Dashboards shall display appointment trends.

# 3. Non-Functional Requirements

## 3.1 Usability Requirements

### NFR1
The user interface shall be intuitive and easy to navigate.

### NFR2
The system shall comply with WCAG 2.1 accessibility standards.

---

## 3.2 Deployability Requirements

### NFR3
The system shall be deployable on Linux and Windows servers.

### NFR4
The system shall support Docker container deployment.

---

## 3.3 Maintainability Requirements

### NFR5
The system documentation shall include API documentation.

### NFR6
The codebase shall follow modular architecture principles.

---

## 3.4 Scalability Requirements

### NFR7
The system shall support at least 1,000 concurrent users.

### NFR8
The database shall support horizontal scaling.

---

## 3.5 Security Requirements

### NFR9
All sensitive data shall be encrypted using AES-256 encryption.

### NFR10
The system shall implement role-based access control.

### NFR11
User sessions shall expire after 15 minutes of inactivity.

---

## 3.6 Performance Requirements

### NFR12
Search operations shall complete within 2 seconds.

### NFR13
The system shall maintain 99.9% uptime.

### NFR14
Dashboard pages shall load within 3 seconds.

# 4. Traceability

| Requirement | Stakeholder |
|---|---|
| Appointment Scheduling | Patients, Receptionists |
| Medical Record Management | Doctors |
| Reporting System | Clinic Administrator |
| Security Controls | IT Support Staff |
| Prescription Management | Pharmacists |

# 5. Conclusion

The Smart Clinic Management System requirements aim to improve clinic operations, healthcare service delivery, security, and scalability while addressing stakeholder concerns effectively.
