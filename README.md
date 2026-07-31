# CRM Lead Management Automation

## Overview

An n8n workflow designed to automate lead capture, duplicate
detection, CRM record management, lead ID generation, and
automated notifications.

## Problem

Manually managing incoming leads can result in duplicate
records, inconsistent information, and delays in following up
with potential customers.

## Solution

This workflow automates the lead intake process by receiving
form submissions, checking the CRM for existing leads,
generating a unique Lead ID for new leads, updating the
database, and sending notifications.

## Workflow

Form Submission
↓
Receive Data in n8n
↓
Search Google Sheets
↓
Check if Lead Exists
├── Existing Lead
└── New Lead
      ↓
  Generate Lead ID
      ↓
Update CRM
      ↓
Send Notification / Email

## Technologies

- n8n
- Google Sheets
- Gmail
- Webhooks
- Forms
- JavaScript expressions

## Key Features

- Automated lead capture
- Duplicate lead detection
- Unique Lead ID generation
- CRM record management
- Automated email notifications
- Conditional workflow branching

## Example Lead ID

LEAD-20260630-093658-037

## Project Status

Completed / Improving
