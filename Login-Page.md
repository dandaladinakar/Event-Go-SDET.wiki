# Login Module

## Overview
The User Login Module allows customers to securely log in to the EventGo Application using email or mobile number. This document outlines the functional and technical requirements for ensuring a secure, seamless, and user-friendly login experience.

---

## Functional Requirements

### Login UI & UX
- A simple, intuitive, and responsive login interface.
- Users can log in using:
  - Email + Password
  - Mobile Number + Password
- Required fields:
  - Email or Mobile Number
  - Password (if logging in via email)
  - OTP Input (if logging in via mobile number)
- A “Forgot Password” link for password recovery.
- A "Remember Me" checkbox for persistent login sessions.

### Authentication Process
- Users must enter a valid email/mobile and password or OTP.
- The system verifies credentials against stored encrypted credentials in the database.
- If credentials are correct, redirect the user to the dashboard/homepage.
- If credentials are incorrect, display an appropriate error message.

### Login via OTP (Mobile Login)
- Users enter their mobile number.
- A One-Time Password (OTP) is sent via SMS.
- Users enter the OTP for verification.
- Upon successful verification, log the user in and redirect them to the home screen.

### Password Management
- Passwords must meet security rules:
  - Minimum 8-16 characters.
  - At least one uppercase letter.
  - At least one lowercase letter.
  - At least one number.
  - At least one special character (@, #, $, etc.).
- Passwords should be hashed using bcrypt or Argon2 before storage.
- Password history should prevent reuse of the last 5 passwords.

---

## Forgot Password & Recovery
- Users can reset passwords via “Forgot Password.”
- Upon request:
  - The OTP expires in 1 minute.
  - An OTP has been sent to the registered mobile number.
  - The reset page prompts the user to enter a new password.
- If a user receives a reset email but did not request it, they can report it as a security concern.

---

## Session Management
- Auto logout after 15 minutes of inactivity.
- A warning popup appears 1 minute before session expiry.
- Sessions are revoked when a user logs in from another device.
- Logout option should be available on all pages.

---

## Logging & Monitoring
- All login attempts (success/failure) should be logged.
- Store logs for at least 180 days.
- Display recent login activity (IP address, device, location).
- Detect suspicious logins (e.g., login from an unknown device/IP) and send a security alert.

---

## User Stories
- As a user, I want to log in using email and password for easy access.
- As a user, I want to log in via mobile number and OTP for convenience.
- As a user, I want to receive an alert if someone tries to log into my account from an unknown device.