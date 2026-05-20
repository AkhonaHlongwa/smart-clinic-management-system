# Use Case Specifications — Smart Clinic Management System

# UC1 — Register Patient

## Description
Allows receptionists to register new patients into the system.

## Actor
Receptionist

## Preconditions
- Receptionist is logged into the system.

## Postconditions
- Patient record is created successfully.

## Basic Flow
1. Receptionist selects "Register Patient".
2. Receptionist enters patient details.
3. System validates information.
4. System stores patient record.

## Alternative Flow
- If mandatory fields are missing, the system displays an error message.

---

# UC2 — Login

## Description
Allows users to authenticate into the system.

## Actor
Patient, Doctor, Receptionist, Administrator

## Preconditions
- User account exists.

## Postconditions
- User gains access to authorized features.

## Basic Flow
1. User enters username and password.
2. System validates credentials.
3. System grants access.

## Alternative Flow
- Invalid credentials generate an error message.

---

# UC3 — Schedule Appointment

## Description
Allows patients and receptionists to schedule appointments.

## Actor
Patient, Receptionist

## Preconditions
- Patient account exists.

## Postconditions
- Appointment is scheduled successfully.

## Basic Flow
1. User selects appointment date.
2. System checks doctor availability.
3. System confirms booking.
4. Notification is sent.

## Alternative Flow
- If the selected time slot is unavailable, another slot is suggested.

---

# UC4 — Manage Medical Records

## Description
Allows doctors to update patient medical records.

## Actor
Doctor

## Preconditions
- Doctor is authenticated.

## Postconditions
- Medical records are updated.

## Basic Flow
1. Doctor searches patient record.
2. Doctor updates diagnosis and notes.
3. System saves changes.

## Alternative Flow
- Unauthorized access attempt is denied.

---

# UC5 — Generate Prescription

## Description
Allows doctors to issue prescriptions.

## Actor
Doctor

## Preconditions
- Patient consultation completed.

## Postconditions
- Prescription is stored and visible to pharmacists.

## Basic Flow
1. Doctor selects patient.
2. Doctor enters medication details.
3. System stores prescription.

## Alternative Flow
- Invalid medication details generate validation errors.

---

# UC6 — Send Notifications

## Description
Sends appointment reminders to patients.

## Actor
System

## Preconditions
- Appointment exists.

## Postconditions
- Notification delivered successfully.

## Basic Flow
1. System identifies upcoming appointments.
2. Notification is generated.
3. SMS or email is sent.

## Alternative Flow
- Failed delivery attempts are logged.

---

# UC7 — Generate Reports

## Description
Allows administrators to generate operational reports.

## Actor
Administrator

## Preconditions
- Administrator logged in.

## Postconditions
- Report generated successfully.

## Basic Flow
1. Administrator selects report type.
2. System retrieves data.
3. Report is generated.

## Alternative Flow
- Missing data generates an empty report notice.

---

# UC8 — Process Billing

## Description
Allows administrators to process patient billing.

## Actor
Administrator

## Preconditions
- Patient services recorded.

## Postconditions
- Invoice generated successfully.

## Basic Flow
1. Administrator selects patient.
2. System calculates charges.
3. Invoice is generated.

## Alternative Flow
- Invalid billing details produce an error.
