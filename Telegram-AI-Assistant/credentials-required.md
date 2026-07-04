# Required Credentials

Before using this workflow, configure the following credentials in n8n.

| Service                | Required | Purpose                                         |
| ---------------------- | -------- | ----------------------------------------------- |
| Telegram Bot API       | ✅        | Receive and send Telegram messages              |
| Google Gemini API      | ✅        | AI reasoning and natural language understanding |
| Gmail OAuth2           | ✅        | Send and retrieve emails                        |
| Google Calendar OAuth2 | ✅        | Create and retrieve calendar events             |
| Google Sheets OAuth2   | Optional | Read data from Google Sheets                    |

## Required APIs

Enable the following APIs in your Google Cloud Project:

- Gmail API
- Google Calendar API
- Google Sheets API

## Notes

- Never commit API keys or OAuth credentials to GitHub.
- Create your own credentials in n8n after importing the workflow.
- Store secrets securely using n8n Credentials or environment variables.