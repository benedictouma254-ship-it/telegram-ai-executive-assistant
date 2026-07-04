# 🤖 Telegram AI Executive Assistant (n8n)

An AI-powered executive assistant built with **n8n** that allows users to interact with **Telegram** to manage emails, calendars, and Google Sheets using natural language powered by **Google Gemini**.

---

## 🚀 Features

- 📩 Send emails through Gmail
- 📥 Read recent Gmail messages
- 📅 Create Google Calendar events
- 📆 View upcoming calendar events
- 📊 Retrieve information from Google Sheets
- 🧠 AI-powered intent detection using Google Gemini
- 💬 Conversation memory for contextual chats
- 🤖 Natural language interaction through Telegram

---

## 🏗️ Workflow Overview

The workflow follows this process:

```text
Telegram User
      │
      ▼
Telegram Trigger
      │
      ▼
AI Agent (Google Gemini)
      │
      ├──────────────┐
      │              │
      ▼              ▼
 Gmail Tools   Google Calendar
      │              │
      └──────┬───────┘
             │
             ▼
 Google Sheets (Optional)
             │
             ▼
Telegram Response
```

---

## 📸 Workflow Screenshot

Place your workflow screenshot here.

```
images/workflow.png
```

GitHub will automatically display it using:

```markdown
![Workflow](images/workflow.png)
```

![Workflow](images/workflow.png)

---

## 🛠 Technologies Used

- n8n
- Telegram Bot API
- Google Gemini API
- Gmail API
- Google Calendar API
- Google Sheets API
- LangChain Agent
- Buffer Memory

---

## 📂 Project Structure

```text
Telegram-AI-Assistant/
│
├── README.md
├── workflow.json
├── setup-guide.md
├── credentials-required.md
├── sample-prompts.md
├── CHANGELOG.md
├── LICENSE
├── .gitignore
│
└── images/
    ├── workflow.png
    └── architecture.png
```

---

## ⚙️ Installation

1. Clone or download this repository.
2. Import `workflow.json` into n8n.
3. Create and connect the required credentials.
4. Activate the workflow.
5. Start chatting with your Telegram bot.

See `setup-guide.md` for detailed installation steps.

---

## 🔐 Required Credentials

The workflow requires:

- Telegram Bot
- Google Gemini API
- Gmail OAuth2
- Google Calendar OAuth2
- Google Sheets OAuth2

More information is available in `credentials-required.md`.

---

## 💬 Example Commands

You can send messages like:

```
Send an email to john@example.com

Schedule a meeting tomorrow at 3 PM

Show my meetings this week

Read my latest emails

What meetings do I have today?

Get employee records from Google Sheets
```

More examples are available in `sample-prompts.md`.

---

## 📌 Current Capabilities

- ✅ Email Automation
- ✅ Calendar Automation
- ✅ Google Sheets Lookup
- ✅ AI Intent Detection
- ✅ Context Memory
- ✅ Telegram Integration

---

## 🚧 Future Improvements

- Voice message transcription
- WhatsApp integration
- Microsoft Outlook support
- Slack integration
- CRM integrations
- AI document generation
- Multi-user authentication

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

Developed by **Benedict Owino**

- LinkedIn: https://linkedin.com/in/benedict-owino-a31b5a2a0
- GitHub: https://github.com/benedictouma254-ship-it

---

⭐ If you found this project useful, consider starring the repository.