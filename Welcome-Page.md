# Welcome Page Requirements

## Overview
The Welcome Page serves as the landing page for users visiting the EventGo application. It provides an overview of available events and categories while ensuring that ticket booking is restricted to registered users. This document outlines the functional and technical requirements for the Welcome Page, covering navigation, event browsing, and booking restrictions for unregistered users.

---

## Functional Requirements

### Welcome Page UI & UX
- The page must have a clean, modern, and mobile-friendly design.
- Users should be able to browse events without logging in.
- Users must sign up or log in before booking tickets.
- The header must contain the following navigation links:
  - Home
  - Events
  - My Bookings
  - Contact
  - Sign In and Sign Up buttons

### Explore by Category
- The page must feature four event categories:
  - Concerts
  - Weddings
  - Corporate
  - Private
- Clicking on a category should redirect the user to a category-specific page displaying relevant events.

### Featured Events Section
- This section must display a list of popular and upcoming events.
- Each event card should include:
  - Event Name
  - Date & Time
  - Price
  - "Book Now" Button

### Book Now Button Behavior
- If the user is logged in, clicking "Book Now" should initiate the booking process.
- If the user is not logged in, they should be redirected to the Sign Up / Sign In page with a prompt:
  - "Please Sign Up or Log In to book this event."

### Footer Section
The footer should include the following sections:

#### Discover
- Links to different pages (About Us, Events, etc.)

#### Help & Support
- FAQs, Customer Service, Terms & Conditions

#### Contact Us
- Support email, phone number, and social media links

---

## User Stories

- As a visitor, I want to browse available events so that I can explore different event options before signing up.
- As a visitor, I want to click on event categories so that I can see events of my interest.
- As a visitor, I want to see event details so that I can decide which event I want to attend.
- As a visitor, I want to click "Book Now" on an event but be prompted to Sign Up or Log In before booking.
- As a registered user, I want to log in and book an event without restrictions.