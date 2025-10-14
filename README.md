# 🧠 AI News Agent – Built with Flowise AI

<img width="1902" height="872" alt="image" src="https://github.com/user-attachments/assets/f051f3d4-fa0a-4dc4-bd5c-53b1c6a6bddf" />
<img width="1600" height="1214" alt="image" src="https://github.com/user-attachments/assets/4c2b7ece-fde8-433c-8809-e301dc2f4f76" />
<img width="1600" height="1197" alt="image" src="https://github.com/user-attachments/assets/191d42fc-94da-4a32-9430-f21ada83b027" />


## 🚀 Overview
This agent fetches the latest **AI news** using an LLM and delivers it to a user's **WhatsApp number** via **Twilio API**. Built entirely in **Flowise AI**, it showcases no-code automation, real-time data fetching, and messaging integration.

## ✅ Step-by-Step Deployment for Flowise AI Agent

### 1. 🧳 Prepare Your Project Folder
Organize your files like this:
```
ai-news-agent/
├── README.md
├── flowise-config.json         # Exported Flowise workflow
├── workflow.png                # Visual diagram of your agent
├── .env.example                # Sample env file (no secrets)
└── assets/
    └── screenshots/            # Optional UI screenshots
```

> 💡 In Flowise, you can export your workflow as JSON. This is your agent’s blueprint.

---

### 2. 🖼️ Create a Visual README.md

## 🧩 Workflow Summary
| Step                  | Description                                  |
|----------------------|----------------------------------------------|
| ✅ Start              | Triggered by user request                    |
| 🛠️ Custom Function    | Prepares query or filters input              |
| 🌐 HTTP Request       | Fetches news from external API               |
| 🤖 LLM (genInfo)      | Summarizes and formats the news              |
| 📲 WhatsApp (Twilio)  | Sends message to user via WhatsApp           |


## 🛠️ Tech Stack
- **Platform:** Flowise AI (Visual Agent Builder)
- **LLM:** OpenAI / Azure OpenAI
- **Messaging:** Twilio WhatsApp API
- **Hosting:** Local or Cloud (e.g., Render, Vercel, Hugging Face Spaces)

## 📂 How to Use
1. Clone the repo:
   ```bash
   git clone https://github.com/yourusername/ai-news-agent.git
   ```
2. Import `flowise-config.json` into your Flowise instance.
3. Set up Twilio credentials in Flowise environment variables.
4. Run the agent and test WhatsApp delivery.

## 🔐 Environment Variables
Create a `.env` file (not committed to GitHub):
```
TWILIO_ACCOUNT_SID=your_sid
TWILIO_AUTH_TOKEN=your_token
TWILIO_WHATSAPP_NUMBER=whatsapp:+14155238886
USER_WHATSAPP_NUMBER=whatsapp:+91xxxxxxxxxx
```

## 🎯 Why This Project?
- ✅ Real-world automation
- 🔗 API orchestration
- 📬 Messaging integration
- 🧠 LLM-powered summarization

## 📣 About Me
**Suchit Gaikwad**  
📍 India  
🔗 [LinkedIn](https://www.linkedin.com/in/suchitgaikwad) | [GitHub](https://github.com/suchitgaikwad)

---

📁 **Need the JSON file to import this agent into your Flowise AI setup?**  
👉 Feel free to **DM me on [LinkedIn](https://www.linkedin.com/in/suchitgaikwad)** or drop a message—happy to share and collaborate!
