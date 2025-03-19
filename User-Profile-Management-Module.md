# User Profile Management Module

## Overview
The **User Profile Management Module** in the **Event Go Application** allows users to manage their **personal information, account settings,** and **preferences**. Users can **update profile details, manage contact information,** and **configure language and time zone settings** for a personalized experience.

---

## Functional Requirements

### 1. Profile Information UI & UX
A dedicated **"Profile"** section in the user dashboard allows users to:
- View and **edit their personal information**.
- Manage **account settings** such as **language, country,** and **time zone**.
- **Update email addresses** and **add additional email contacts**.

#### 1.1 Profile Details Display
Each user profile contains the following information:
- **Profile Picture** *(Displayed at the top left corner)*
- **Full Name** *(Editable field)*
- **Nick Name** *(Optional field, editable)*
- **Gender** *(Dropdown selection: Male, Female, Other)*
- **Country** *(Dropdown selection for country selection)*
- **Language** *(Dropdown for preferred language selection)*
- **Time Zone** *(Dropdown for time zone selection, e.g., IST - UTC+05:30)*

---

### 2. Contact Information Management
Users can manage their **registered email addresses**.

#### 2.1 Email Address Management
- **Display primary email address** *(Non-editable, but can be changed through a verification process)*.
- **Option to add additional email addresses**.
- **Timestamp indicating when the email was added**.

---

### 3. Profile Edit & Save Functionality
Users can modify their profile details by clicking the **"Edit"** button.

#### 3.1 Editing Process
- Clicking **"Edit"** enables the input fields for modification.
- Once changes are made, the user can **save updates**.

#### 3.2 Save & Cancel Options
- **Save Button**: Confirms and applies the changes.
- **Cancel Button**: Discards unsaved changes.

---

### 4. Navigation & Accessibility
Users can navigate between different sections of the application easily.

#### 4.1 Header Navigation
The top navigation menu includes links to:
- **Home**
- **Events**
- **My Bookings** *(Redirects to booking history module)*
- **Contact** *(Support section for assistance)*

#### 4.2 Back Navigation
- A **Back Arrow Icon** allows users to return to the previous screen.

---

## User Stories

### Profile Management
- **As a user**, I want to **update my full name and nickname** to reflect my identity.
- **As a user**, I want to **select my preferred language and time zone** for a better experience.
- **As a user**, I want to **update my gender and country information**.
- **As a user**, I want to **manage my email addresses** and **add additional contacts**.

### User Experience & Navigation
- **As a user**, I want an **easy-to-use interface** to edit and save my profile details.
- **As a user**, I want a **quick way to navigate** between **profile, bookings, and event sections**.
