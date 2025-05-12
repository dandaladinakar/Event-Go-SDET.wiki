# Booking History Module

## Overview
The **Booking History Module** allows users to view past and upcoming event bookings within the **EventGo Application**. This feature enables users to track their **ticket purchases, event details, payment status,** and **booking history** in a structured manner.

---

## Functional Requirements

### Booking History UI & UX
- A dedicated **"My Bookings"** section in the user dashboard.
- Users can view:
  - **Upcoming Bookings** (Future events).
  - **Past Bookings** (Completed events).
  - **Canceled Bookings** (With refund status, if applicable).
- Each booking entry should display:
  - **Event Name & Date**
  - **Venue & Location**
  - **Ticket Type & Quantity**
  - **Total Price Paid**
  - **Booking Status** (Confirmed, Pending, Canceled)
  - **Download/View E-Ticket** option
  - **Refund Status** (if applicable)

### Filter & Search Bookings
- Users can **filter** bookings by:
  - **Date Range** (Last 7 Days, Last 30 Days, All Time).
  - **Event Category** (Concerts, Corporate, Weddings, Private Parties).
  - **Status** (Confirmed, Canceled, Pending).
- A **search bar** for quickly finding a specific booking.

### Booking Details & Actions
- Clicking on a booking should open **detailed information**, including:
  - **Event details, seat selection** (if applicable), and **booking reference number**.
  - **Option to cancel or reschedule** tickets (if allowed by event policy).
  - **Option to download e-ticket** or **resend via email/SMS**.

### Booking Cancellation & Refund Status
- Users can **cancel bookings** directly from the history page *(if cancellation is permitted)*.
- If a **refund is applicable**:
  - Display **refund processing time** *(e.g., "Refund will be processed within 5-7 business days")*.
  - Show **refund status** *(Pending, Processed, Rejected)*.

---

## User Stories

### Booking History
- **As a user**, I want to **view all my past and upcoming bookings** so that I can keep track of my event attendance.
- **As a user**, I want to **filter my booking history** by **date, event type, and status**.

### Ticket Management
- **As a user**, I want to **download my e-ticket** from my booking history.
- **As a user**, I want to **resend my ticket** to my **email or phone** if needed.
- **As a user**, I want to **cancel a booking** if I can’t attend and see the **refund status**.

