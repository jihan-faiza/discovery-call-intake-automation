# Discovery Call Intake Automation

**Fictional Practice Project | Administrative Virtual Assistant**

*Tools: Google Forms · Zapier · Google Sheets*

> **Project disclosure:** This is a fictional practice project created for portfolio demonstration. All company details and submission data are fictional. No real client data was used.

## 1. Project Overview

This fictional practice project demonstrates how I organise incoming discovery call enquiries for a coaching business using a simple administrative workflow.

The workflow connects Google Forms, Zapier, and Google Sheets to capture new enquiries and record them in a central Discovery Call Tracker.

Instead of manually copying information from form submission notifications, the workflow creates a new tracker entry whenever someone submits the form.

The tracker provides a central place to review enquiry records, monitor lead statuses, and carry out manual data quality checks, including duplicate identification and missing information review.

**Project focus:**
- Organising incoming client enquiries.
- Capturing submission data automatically.
- Maintaining a central enquiry tracker.
- Supporting data accuracy through manual review.

**Tools:** Google Forms · Zapier · Google Sheets

**Project type:** Fictional practice project, created for portfolio demonstration.

## 2. The Problem

In this fictional scenario, BrightPath Career Coaching receives approximately 15–30 discovery call enquiries per week.

The business currently relies on email notifications from its enquiry form and manually copies the submitted information into a Google Sheet.

This process may create several administrative challenges:

Missed enquiries: New submissions may be overlooked when the inbox is busy.
Inconsistent records: Manually copying information can lead to formatting differences or data entry errors.
Duplicate submissions: The same person may submit the form more than once, creating multiple records.
Missing information: Incomplete submissions may not be immediately noticeable.
Limited visibility: Without a central tracker, reviewing and monitoring incoming enquiries can become less organised.

For this scenario, the goal is to create a more structured intake process where new submissions are recorded in one place and can be reviewed consistently.

## 3. The Solution

I built and tested a simple workflow connecting Google Forms, Zapier, and Google Sheets.

Workflow: Google Forms → Zapier → Google Sheets

The process works as follows:
1. A prospective client submits the discovery call form.
2. Zapier detects the new form submission.
3. The submitted information is mapped to the corresponding columns in Google Sheets.
4. Zapier creates a new row in the Discovery Call Tracker.
5. The new record receives a default New lead status and a Not Checked duplicate status.

This workflow reduces the need to manually copy submission details into the tracker and provides a central record for reviewing incoming enquiries.

### Workflow Screenshot

![Zapier workflow connecting Google Forms to Google Sheets](screenshots/zapier-workflow.png)

*The Zap captures new form responses and creates a row in the discovery call tracker.*

## Administrative review

The automation handles data capture, while data quality checks are performed separately through manual review.

This includes:

Reviewing incomplete information.
Checking potential duplicate submissions.
Standardising names and date formats where needed.
Flagging submissions without contact consent.

These checks are not automated by the Zapier workflow. They are part of the subsequent administrative review process.

## 4. Handling Data Quality Challenges

I tested the workflow using seven intentionally inconsistent sample submissions.

The test data included:

- **Inconsistent name formatting:** Names appeared in different capitalisation formats.
- **International phone numbers:** Phone numbers included country codes and different formatting.
- **Missing information:** Some optional or test fields were left blank.
- **Duplicate submission:** Emily Chen appeared twice with slightly different details.
- **Missing consent:** One submission did not include consent to be contacted.

### How I handled the data

## 1. Name and date standardisation
I made name capitalisation and date display formats consistent in the tracker to improve readability.

## 2. Phone number formatting
I established a consistent example for phone number input and adjusted the spreadsheet display format to make international numbers easier to read.

## 3. Missing information
Blank fields were labelled Not provided where appropriate, making incomplete records easier to identify during review.

## 4. Duplicate submission review
The two submissions from Emily Chen were identified during manual review. The repeated record was marked Duplicate and given a note linking it to the earlier submission.
The record was not silently deleted, allowing both submissions to remain visible for reference.

## 5. Consent review
The submission without consent was flagged for review rather than treated as permission to contact the person.

These data-cleaning and review steps were performed manually after the automated intake process. They were not handled automatically by Zapier.
### Discovery Call Tracker

![Discovery Call Tracker showing sample submissions and data quality flags](screenshots/discovery-call-tracker-1.png) 
![Discovery Call Tracker showing sample submissions and data quality flags](screenshots/discovery-call-tracker-2.png)

*The tracker provides a central view of submissions, lead status, duplicate flags, and missing information.*

## 5. Outcome

Testing confirmed that new form responses could be transferred to Google Sheets automatically 
through the Form → Zapier → Sheets workflow

The project produced:

- One working intake workflow connecting Google Forms, Zapier, and Google Sheets.
- One central Discovery Call Tracker for organising incoming enquiries.
- Seven sample submissions used to review data quality.
- A separate duplicate status field to support manual duplicate checks.
- Clear labels for missing information to make incomplete records easier to identify.

The project demonstrated how basic automation can support administrative data capture while keeping data quality decisions under human review.
As this was a fictional practice project, no real client time savings, revenue increases, or conversion improvements were measured.

## 6. Key Learnings

This project showed me that automating data entry is only one part of organising an administrative workflow.
The process also needs clear rules for handling information after it enters the tracker.

Through this project, I learned the importance of:

**Planning the process**: Understanding how information should move through the workflow before setting up the automation.

**Accurate data mapping**: Making sure form responses are transferred to the correct spreadsheet columns.

**Consistent data formatting**: Using clear formatting rules to make records easier to review.

**Incomplete information handling**: Making missing details visible rather than leaving them unexplained.

**Duplicate review**: Keeping potential duplicate records visible until they have been checked.

**Human judgement**: Flagging situations such as missing consent instead of making assumptions.

**Ongoing maintenance**: Reviewing the workflow and tracker as administrative requirements change.

**My key takeaway**: Automation can make data capture more consistent, but reliable administration still depends on clear procedures, accurate records, and careful human review.

## 7. Tools Used

This project used three tools to build and test the discovery call intake workflow.

**Google Forms** — Collects discovery call enquiries through an online form.

**Zapier** — Connects Google Forms to Google Sheets and transfers new submission data automatically.

**Google Sheets** — Stores incoming enquiries in a central Discovery Call Tracker and supports manual data review.

## 8. Project Scope

This project focused on building and testing a basic Google Forms → Zapier → Google Sheets intake workflow for a fictional coaching business.

## Included in the project  

Capturing new discovery call form submissions.

Transferring submitted information to Google Sheets automatically.

Creating a new row in the Discovery Call Tracker.

Assigning default New lead status and Not Checked duplicate status.

Reviewing sample records for inconsistent formatting, missing information, duplicate submissions, and missing contact consent.

Recording data quality issues through manual review.

## Outside the project scope 

The workflow did not include:

AI-powered data processing.

Automatic email replies or follow-up messages.

Calendar integration or discovery call scheduling.

CRM integration.

Fully automated duplicate detection.

Automated data cleaning or consent decisions.

Duplicate identification, data standardisation, and consent review were handled manually after submission. Zapier was used for data transfer, not for making administrative decisions.

---

*This project demonstrates a basic administrative intake workflow supported by automation, with human review retained for data quality and follow-up decisions.*
