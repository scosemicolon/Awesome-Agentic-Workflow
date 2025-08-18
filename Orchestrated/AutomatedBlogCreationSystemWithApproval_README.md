<!-- Original Repository Metadata
Repository: AutomatedBlogCreationSystemWithApproval
URL: https://github.com/vanshpatelx/AutomatedBlogCreationSystemWithApproval
Stars: 8
Language: Python
Description: aims to create an automated blog creation system using the Gemini Pro language model and various agents orchestrated by autogen The system includes a Telegram bot for user interaction, a multi-agent setup for blog creation, integration with Notion for storing drafts, and a notification system for approval and publishing.
Primary Category: Orchestrated
All Categories: Orchestrated, Multi-Agent
Summarized on: 2025-08-02 00:09:06
-->

# Project: Automated BlogCreation System 🐍 (0⭐)

## 🌐 Repository Link  
https:// github.com/van shpatel x/Autom atedBlogCreationSys temWithApprova l

## ✅ Category  
**Primary Cat egory: Orch estrated**  
- Systems wi th centrali zed orchestrati on and coordina tion mechani sms  
- **Evi dence**: Found keyword s: orchestrat ion, orchestrat ed  
- Additional relev ant cat egories: Multi-Ag ent  

## 📘 Description  
The project implements an automated blogging system that leverages the Gemini Pr o language model along with AutoGen to orchestrate multiple agents for content generation, publication, and notification. It integrates with Telegram for user interac tion, Notio n for draft storag e, and provides a notificatio n system for approv al and publishin g. A system archit ecture diagram is included to illustrate the components and their interactions.

## 🧾 Paper Source  
No paper sourc e mentioned  

## 🔧 Method / Approach  
The system employs a **multi-agent architecture** orchestrated via **AutoGen**, where different agents perform specialized tasks:  
- Content Generation: Uses **Gemini Pr o** through a chain of four sub-agents (Senior Researcher, Insight Research er, Tech Content Strat egist, Markdown Formatt er) to generate blog content.  
- Notio ns Publication: A dedicated agent uploads the generated con tent into a Notion wor ks pace for draft management.  
 - Notification: A Notifier agent sends a preview lin k to the us er via Telegram, allowing them to review and approve the blog.  
The entire workflow is driven by a **Telegram bot**, which serves as the primary user interface. The backend also uses **Streamlit**, **LangChain**, and **PostgreSQL** for data handling and API integrations.

## 💡 How to U se  
### Installation Steps  
1. **Clone the repo**:
```bash
git clone https:/ /github.com /van shpat elx/Aut omatedBlogCreatio nSystemWithApp roval
cd Automate dBlogCreationSy stemWithAppro val
```
2. **Install dependencie s**:
```
pip install - r requiremen ts.txt
```

### Setup Environment Variables  
Create a `. env` file with the following keys:
```dotenv
TELEGRAM_API_TOK EN=your_t elegram_api_toke n_here
NOTION_API_TOKE N=your_notio n_api_token_he re
GOOGLE_API_KEY =your_goo gle_api_key_h ere
``

### Running the System  
Ensure all services (Telegram bot, Streamlit app, PostgreSQL) are running and configured properly before starting the application.

## ⚙️ Citation  
No citation provid ed