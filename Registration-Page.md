# Registration Page

## Overview
The User Registration Page is the entry point for customers to create an account on the EventGo Application. This document outlines the functional and technical requirements for ensuring a seamless, secure, and user-friendly registration process.

---

## Functional Requirements

### Registration Page UI & UX
- The registration page should have a clean, responsive, and mobile-friendly UI.
- Users can sign up via:
  - Email
  - Mobile Number
- Required fields:
  - Full Name
  - Email Address / Mobile Number
  - Password
- A “Sign In” link for existing users.

### Registration Process
- Users enter their email or mobile number.
- A One-Time Password (OTP) is sent via SMS (for mobile number registration).
- Users must enter the OTP to verify their identity.
- After OTP verification, users set their password and complete the profile setup.
- Redirect users to the home screen upon successful registration.

### Password Management
- Password must follow these security requirements:
  - Minimum 8-16 characters.
  - At least one uppercase letter.
  - At least one lowercase letter.
  - At least one number.
  - At least one special character (@, #, $, etc.).
- Password should be hashed using bcrypt or Argon2 before storage.

### Terms & Conditions & Privacy Policy
- Users must agree to:
  - Terms of Service
  - Privacy Policy
- Display a checkbox:
  - ✅ "I agree to the Terms & Conditions and Privacy Policy."
- Restrict registration attempts to five per minute using API throttling.
- If multiple failed OTP attempts are detected from the same IP address, block the IP for one hour.

---

## User Stories

- As a customer, I want to register using my email or mobile number so that I can access the platform.
- As a customer, I want to receive an OTP for verification to confirm my identity.
