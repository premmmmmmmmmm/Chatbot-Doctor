# Chatbot-Doctor

An n8n workflow for a **Doctor Appointment Chatbot** (City Clinic) powered by n8n Chat Trigger and Google Sheets for session state and appointment management.

## Features

- **Book Appointment**: Step-by-step guided flow to select a doctor, choose a date/time slot, enter patient details (name, age, visit reason), and generate a booking ID (e.g. `AP101`).
- **View Appointments**: Lists all active (`Confirmed`) appointments for the current user session.
- **Cancel Appointment**: Cancels an existing appointment by Booking ID and updates its status to `Cancelled` in Google Sheets.
- **Customer Support**: Displays clinic support phone number and hours.

## Workflow Overview

The workflow is defined in [`doctor-chatbot.json`](doctor-chatbot.json) (`Doctor Appointment Chatbot (n8n Chat)`):

1. **When chat message received** (`@n8n/n8n-nodes-langchain.chatTrigger`) — Receives incoming chat messages and `sessionId`.
2. **Edit Fields** — Extracts `phone` (mapped from `sessionId`) and `message` (trimmed `chatInput`).
3. **Get Session** & **Get Appointments** (Google Sheets) — Fetches the user's current conversation step and active appointments.
4. **Bot Brain** (Code node) — Runs the state machine (`MENU`, `CHOOSE_DOCTOR`, `CHOOSE_SLOT`, `ENTER_NAME`, `ENTER_AGE`, `ENTER_REASON`, `CANCEL_ID`) and determines the next action.
5. **Save Session** (Google Sheets) — Upserts session state by `phone`.
6. **Check Action** (Switch node) — Routes to:
   - **Create Appointment** (`CREATE_APPOINTMENT`) — Appends a `Confirmed` row to `Appointments`.
   - **Cancel Appointment** (`CANCEL_APPOINTMENT`) — Updates the matching `booking_id` row to `Cancelled`.
   - **Format Chat Reply** — Returns `replyText` as `output`.

## Google Sheets Setup

Create a Google Sheet with two tabs and connect your Google Sheets credential to the four Google Sheets nodes (`Get Session`, `Get Appointments`, `Save Session`, `Create Appointment`, `Cancel Appointment`):

### 1. `Sessions`
| Column | Description |
| --- | --- |
| `phone` | Session / user identifier (matching column) |
| `step` | Current conversation state |
| `doctor` | Selected doctor |
| `date_time` | Selected slot |
| `name` | Patient full name |
| `age` | Patient age |
| `reason` | Reason for visit |

### 2. `Appointments`
| Column | Description |
| --- | --- |
| `booking_id` | Generated booking ID (e.g. `AP123`, matching column for cancellations) |
| `phone` | Session / user identifier |
| `doctor` | Selected doctor |
| `date_time` | Appointment slot |
| `name` | Patient full name |
| `age` | Patient age |
| `reason` | Reason for visit |
| `status` | `Confirmed` or `Cancelled` |

## Getting Started

1. Open your n8n instance.
2. Import [`doctor-chatbot.json`](doctor-chatbot.json) via **Workflows → Import from File**.
3. Configure Google Sheets OAuth2/Service Account credentials and select your spreadsheet in each Google Sheets node.
4. Activate the workflow and test it using n8n's built-in chat interface.
