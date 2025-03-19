# E-Ticket Delivery via Email/SMS

## Overview
The E-Ticket Delivery Module ensures that users receive a digital ticket via email and SMS after successfully booking an event. The e-ticket includes essential details such as the event name, date, venue, QR code, and seat number (if applicable). This document outlines the functional and technical requirements for secure and seamless ticket delivery.

---

## Functional Requirements

### E-Ticket Generation
- After successful booking and payment, an e-ticket is automatically generated.
- Each e-ticket includes:
  - **Event Name**
  - **Event Date & Time**
  - **Venue & Address** (with Google Maps link)
  - **Ticket Type & Seat Number** (if applicable)
  - **Unique QR Code** for check-in
  - **Booking Reference Number**
  - **Organizer Contact Information**

### E-Ticket Delivery via Email
- The system should automatically send an email to the user’s registered email address.
- The email must include:
  - A **PDF attachment** of the e-ticket.
  - A **download link** to access the ticket via the app.
  - Event reminders and additional instructions.
- **Email Subject:**  
  `"[Event Name] - Your E-Ticket is Ready!"`

### E-Ticket Delivery via SMS
- Users also receive an **SMS notification** with:
  - **Booking Confirmation**
  - **Event Details** (Date, Time, Venue)
  - A **shortened link** to download the e-ticket (e.g., bit.ly/event123)
- **Example SMS:**  
  `"Your ticket for Coldplay Live on March 18, 2025, at Madison Square Garden is confirmed! Show this QR code at entry: [shortened link]. Enjoy the event!"`

### In-App Access to E-Tickets
- Users can **view and download** their e-tickets under the **"My Tickets"** section in the app.
- Option to **resend the ticket** to email/SMS if not received.

### Event Reminders
- Automated reminders via email/SMS:
  - **24 hours before** the event.
  - **1 hour before** the event.

---

## User Stories

### E-Ticket Delivery
- As a user, I want to receive my e-ticket via **email** so that I can access it anytime.
- As a user, I want to receive an **SMS confirmation** with my ticket details.
- As a user, I want to **view and download** my e-ticket from the app.

### Ticket Resend & Event Reminders
- As a user, I want to **resend** my e-ticket to my **email/SMS** if I didn’t receive it.
- As a user, I want to receive a **reminder before the event** so I don’t forget.

