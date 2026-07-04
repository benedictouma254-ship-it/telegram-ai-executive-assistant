# Telegram AI Executive Assistant - Setup Guide

## Prerequisites

Before importing the workflow, make sure you have:

- An n8n instance (Cloud or Self-hosted)
- A Telegram Bot
- A Google Cloud Project
- Google OAuth credentials
- A Google Gemini API key

---

# Step 1 - Import the Workflow

1. Open your n8n instance.
2. Click **Import from File**.
3. Select `workflow.json`.
4. The workflow will be imported into your workspace.

---

# Step 2 - Configure Telegram

1. Open **Telegram Trigger**.
2. Create a new Telegram credential.
3. Paste your Telegram Bot Token.
4. Save the credential.

Do the same for the **Send a text message** node.

---

# Step 3 - Configure Google Gemini

1. Open the **Google Gemini Chat Model** node.
2. Create a new Google Gemini API credential.
3. Paste your Gemini API key.
4. Save.

---

# Step 4 - Configure Gmail

Open the Gmail nodes.

Create a Gmail OAuth2 credential.

Assign it to:

- Send a message in Gmail
- Get many messages in Gmail

---

# Step 5 - Configure Google Calendar

Create a Google Calendar OAuth2 credential.

Assign it to:

- Create an event in Google Calendar
- Get many events in Google Calendar

Choose your preferred calendar.

---

# Step 6 - Configure Google Sheets

Create a Google Sheets OAuth2 credential.

Assign it to:

- Get row(s) in sheet in Google Sheets

Update the Spreadsheet ID and Sheet Name if required.

---

# Step 7 - Activate the Workflow

Click **Activate** in n8n.

Your Telegram AI Assistant is now ready.

---

# Testing

Try sending the following messages to your Telegram bot:

- Send an email to john@example.com
- Schedule a meeting tomorrow at 2 PM
- Show my meetings today
- Read my latest emails

If everything is configured correctly, the workflow will execute automatically.

---

# Troubleshooting

## Telegram not responding

- Check the Bot Token.
- Ensure the workflow is active.

## Gmail errors

- Verify Gmail OAuth permissions.
- Reconnect the Gmail credential.

## Calendar errors

- Confirm Calendar OAuth is valid.
- Verify calendar access.

## Google Sheets errors

- Confirm Spreadsheet permissions.
- Verify Spreadsheet ID and Sheet Name.

## Gemini errors

- Check the API key.
- Ensure the Gemini API is enabled.

---

# Support

If you encounter issues, verify all credentials are connected and authorized before testing again.