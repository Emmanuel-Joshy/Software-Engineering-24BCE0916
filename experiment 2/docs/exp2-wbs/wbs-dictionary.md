# WBS Dictionary — Hospital OPD Appointment System

**Student:** Emmanuel Joshy (`24BCE0916`)  
**Repository:** https://github.com/Emmanuel-Joshy/Software-Engineering-24BCE0916  
**100% Rule Verification:** 6 Level-1 Deliverables, 14 Level-2 Work Packages, 372 Nominal Hours (each work package is 16–36 hours, within the 8–80 hour guideline).

## Detailed WBS Dictionary Entries (7 Core Work Packages)

| WBS ID | Work Package | Description | Deliverable | Owner | Acceptance Criterion |
|---|---|---|---|---|---|
| **1.1** | Patient Registration & Auth | Implements patient onboarding with phone/email validation, password hashing, and role-based login session management. | Auth API endpoints + registration UI + unit tests | Emmanuel Joshy (`24BCE0916`) | New patient registers cleanly; duplicate phone numbers are rejected; valid login returns a session token in under 300 ms. |
| **2.3** | Atomic Slot Booking & Concurrency Lock | Handles slot reservation using database row-level locking (`SELECT ... FOR UPDATE`) to prevent double-booking under simultaneous requests. | Transactional booking service + concurrency test suite | Emmanuel Joshy (`24BCE0916`) | Under 20 concurrent booking requests for the same doctor slot, exactly 1 succeeds and 19 receive an HTTP 409 conflict without orphan records. |
| **3.1** | Check-in & Sequential Token Generator | Enables receptionists to mark arriving patients as checked in and generate monotonic department-prefixed OPD tokens (e.g., `OPD-GM-01`). | Check-in workflow + atomic token sequence generator | Emmanuel Joshy (`24BCE0916`) | Every checked-in visit receives a unique non-repeating token per department per day; no-show grace rules work as configured. |
| **3.2** | Live Lobby Token Display Board | Provides a real-time screen for waiting areas showing each department's currently serving token, room number, and next three queued tokens. | Lobby display web view + auto-refresh/SSE feed | Emmanuel Joshy (`24BCE0916`) | Token state changes triggered by a doctor or receptionist appear on the lobby board within 3 seconds without manual page reload. |
| **4.1** | Doctor Notes & E-Prescription Entry | Allows doctors to record structured clinical observations, diagnosis summary, and itemized medication dosages against the active OPD token. | Consultation form + e-prescription persistence API | Emmanuel Joshy (`24BCE0916`) | Submitted e-prescriptions validate dosage fields, lock the consultation status to `Completed`, and become immediately visible to pharmacy. |
| **5.1** | SMS Reminder & Delay Broadcast Gateway | Integrates an external notification gateway adapter to dispatch booking confirmations, 2-hour no-show reminders, and doctor delay alerts. | Notification adapter + retry queue + audit log | Emmanuel Joshy (`24BCE0916`) | Confirmations and delay alerts queue asynchronously; simulated gateway timeouts trigger 3 automated retries and log failure status cleanly. |
| **6.2** | Design/Code Inspections & End-to-End Testing | Executes FDD design/code inspection checklists alongside automated JUnit/pytest, Selenium UI, and JMeter concurrency load tests. | Inspection checklist + automated test report | Emmanuel Joshy (`24BCE0916`) | 100% of critical user stories pass end-to-end tests with zero open high-severity defects before final release tagging. |
