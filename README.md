
# Cold Email Outreach Automation using n8n

An end-to-end recruiter outreach automation project built using n8n to streamline repetitive email outreach for Catalog Operations and Marketplace Operations job opportunities.

## Project Overview

This project automates the process of sending personally written outreach emails to recruiters through a scheduled n8n workflow.

It includes automated contact selection, email delivery, execution tracking, and a separate test workflow to verify email functionality before running the main automation.

## Key Features

- Scheduled email automation on weekdays (Monday–Friday).
- Automated execution every 5 minutes between 8:00 AM and 9:55 PM IST.
- Contact selection and email processing.
- Configured daily sending limit.
- Email execution and progress tracking.
- Separate test workflow for validating email delivery.
- Error handling and execution monitoring.

## Workflow Architecture

**Main Workflow:**

Schedule Trigger → Pick Next Contact → Send Email → Record Result

**Test Workflow:**

Manual Trigger → Build Test Email → Send Test Email

## Technology Stack

- n8n – Workflow automation
- Gmail / SMTP – Email delivery
- JavaScript – Workflow logic and data processing

## Project Demo

🎥 **[Watch the Cold Email Outreach Automation Demo](https://github.com/kennethhagin/cold-email-outreach-automation/blob/main/cold-email-outreach-automation-Demo.mp4.mov)**

A screen recording demonstrating the n8n workflow execution, automated email process, and execution tracking.

## Workflow JSON

The repository includes a sanitized, inactive workflow JSON file with sample contact data and placeholder personal information.

## Security & Usage Notes

- The published workflow uses dummy contact records.
- Personal information and credential references have been removed.
- Configure your own email credentials and authorized contact list before using the workflow.
- Review sending limits and applicable email policies before activation.
- The uploaded workflow is inactive by default.

## Disclaimer

This project is intended for demonstration and learning purposes. All outreach messages are personally written, and recruiter responses are handled manually.
