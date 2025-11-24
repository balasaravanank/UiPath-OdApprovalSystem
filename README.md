# UiPath - OD (On-Duty) Request Approval Automation

This repository contains a UiPath automation project that manages the student OD request and approval workflow.
It enables students to submit OD requests and allows faculty or admin users to approve or reject them.
The system also sends email notifications to students after approval or rejection.

---

## Project Overview

* Built Using: UiPath Studio (Modern Design Experience)
* Goal: Automate the student OD approval process
* Automation Components:

  * Student request submission
  * Admin approval workflow
  * Excel-based data storage
  * Automated email notifications

This automation eliminates manual forms and reduces communication delays.

---

## Features

### Student Request Submission

The workflow collects:

* Student Name
* Register Number
* Reason for OD
* Requested Date
* Student Email

Each request is appended into an Excel sheet with:

* A unique incremental ID
* Status set to "Pending"
* Empty Remarks

### Admin Approval Interface

The admin review workflow:

* Reads all pending requests
* Displays each request to the admin
* Accepts input:

  * `A` for Approve
  * `R` for Reject
* Allows remarks input
* Updates request record

### Email Notification

After an approval or rejection:

* The student receives an email that includes:

  * Approval status
  * Remarks
  * Student name

---

## Technologies Used

* UiPath Studio
* Excel Workbook activities
* SMTP / Gmail mail activities
* Input Dialog activities
* DataTable operations
* Conditional branching (If / Else)

---

## Project Structure

```
OD_Approval_System
 ├── Main.xaml
 ├── Add_Request.xaml
 ├── Approve_Requests.xaml
 ├── OD_Requests.xlsx
 └── project.json
```

---

## Excel Database Format

The OD data is stored in an Excel sheet with the following column structure:

```
ID | StudentName | RegisterNumber | Reason | RequestDate | Status | Remarks | StudentEmail
```

Initial values:

* Status: Pending
* Remarks: Empty

---

## Workflow Summary

### Add_Request.xaml

1. Collect student input
2. Read existing Excel data
3. Generate `NewID = RowCount + 1`
4. Append a new row with Request data
5. Write back to Excel

### Approve_Requests.xaml

1. Load the Excel table
2. Loop through rows with `Status = Pending`
3. Display student request details
4. Admin selects Approve (A) or Reject (R)
5. Admin adds remarks
6. Update Status and Remarks
7. Write updated table back to Excel
8. Send notification email

### Main.xaml

Provides the main entry:

```
1 = Add new student OD request
2 = Review/Approve pending requests
```

---

## Email Configuration

The automation uses Gmail SMTP.

### Required Settings

* SMTP Server: smtp.gmail.com
* Port: 587
* Secure: STARTTLS
* Username: Gmail ID
* Password: Gmail App Password

### Gmail Setup Steps

1. Enable Google 2-Step Verification
2. Create App Password
3. Select:

   * App: Mail
   * Device: Windows
4. Use the generated 16-character password in UiPath

Do not use the normal Gmail password.

---

## Dependencies

Install via UiPath Manage Packages:

* UiPath.System.Activities
* UiPath.Excel.Activities
* UiPath.Mail.Activities

---

## How to Run

1. Clone or download the repository
2. Open project in UiPath Studio
3. Check file path of `OD_Requests.xlsx`
4. Configure Gmail credentials in the Send SMTP activity
5. Run `Main.xaml`
6. Choose:

   * 1 → Add Student Request
   * 2 → Approve Requests

---

## Use Cases

* College OD management
* Internship leave automation
* Workshop or event permissions
* HR leave approval workflows

---
## Screenshots

### 1. Student Request Input
This workflow collects student data and appends the request to the Excel sheet.
<img width="3840" height="2160" alt="Screenshot 2025-11-24 224954" src="https://github.com/user-attachments/assets/793c03fa-ce0b-493a-b66a-74e8cd6ef5de" />
<img width="3840" height="2160" alt="Screenshot 2025-11-24 224809" src="https://github.com/user-attachments/assets/2c6e858d-711b-4bc8-9f04-6cc0f94475ec" />
<img width="3840" height="2160" alt="Screenshot 2025-11-24 224821" src="https://github.com/user-attachments/assets/192c5760-1258-4a00-b5e4-278a8e076741" />
<img width="3840" height="2160" alt="Screenshot 2025-11-24 224834" src="https://github.com/user-attachments/assets/8683c421-f8bb-4660-970a-bf0a0e24f2c8" />
<img width="3840" height="2160" alt="Screenshot 2025-11-24 224850" src="https://github.com/user-attachments/assets/41a220f3-560c-4655-a74c-9d1b4be2c3a7" />


### 2. Approval / Rejection Interface
Admin reviews pending OD requests and adds remarks.
<img width="3840" height="2160" alt="Screenshot 2025-11-24 224919" src="https://github.com/user-attachments/assets/558541c1-df07-45ae-8745-bcb7a2530601" />
<img width="3840" height="2160" alt="Screenshot 2025-11-24 224954" src="https://github.com/user-attachments/assets/d4c9299c-428a-4e5e-a001-493d64da47e6" />
<img width="3840" height="2160" alt="image" src="https://github.com/user-attachments/assets/21533035-4b52-47a9-81e9-b8077c4baf2b" />





