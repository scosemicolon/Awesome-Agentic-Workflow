<!-- Original Repository Metadata
Repository: X-ai-agent
URL: https://github.com/hireshBrem/X-ai-agent
Stars: 8
Language: TypeScript
Description: Interact with tweets autonomously using AI agents
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 23:35:37
-->

# X-AI-Agent (0 stars)

## 📘 Repository Link  
https:// github.com/ hiresh Brem / X- ai-agent  

## 🧩 Category  
**Primary category: Autonomous**  
- **Autonomous systems**: Capable of performing tasks independently without human intervention  
- *Evidence*: Found keyword: "Autonomous" in features list  

**All relevant categories:**  
- Autonomous  
- Web Automation  
- AI Agents  
- Browser Automation  
  

## ✍️ Description  
X (formerly Twitter) AI-Agent is an autonomous web agent designed to interact with tweets on the X platform. Built using BrowserUse and BrowserBase, it enables auto-replying to tweets through a combination of frontend and backend technologies. The system includes a simple-to-use web interface, supports observation of agent actions via session recordings, and utilizes open-source tools like FastAPI, LangChain, and Playwright for its implementation.  

## 🔎 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

---

## 🔍 Method/ Approach  
The project follows a modular architecture consisting of a **frontend** and **backend** component:

### Frontend (Client)  
- Built with **NextJS 14**, **TypeScipt**, **TailWindCSS**, **Radux UI**, **ZUSTAND**, and **Framermotion**  
  - Provides a user-friendly interface for managing AI agents  
  – Enables configuration of API keys and agent behavior  
  — Offers real-time session playback and monitoring  

### Backend (Server)  
Built with **Fast API** and uses the following libraries:  
- `BrowserUse`: For browser automation integrated with large language models (LLMs)  
  → Enables interaction with X (formerly known as Twitter)  
– `BrowserBase`: Provides scalable browser infrastructure for automation tasks  
– **Langchain**: Used for integrating LLM capabilities into the automation workflow  
– Playwright: Underlying browser automation tool for executing tasks  

### Workflow Overview  
1. User logs in with X credentials, creating a session context (stored via cookies)  
2. Agent runs autonomously to perform predefined tasks such as replying to tweets  
3. Session recordings are generated for review and debugging purposes  
4. All sensitive data is stored locally to ensure privacy  

---

### Key Technologies  
- LLM Integration (via BrowserUse & LangChain)  
— Browser Automation (BrowserBase + Playwright)  
→ Web Interface (Next.js + TypeScript)  
> API-based communication between frontend and server  

---

# 🛠️ How to use  
### Prerequisite  
- Free **BrowserBase API key** and Project ID  
- A valid **OpenAI API key**

### Setup Instructions  

#### 1. Client Setup  
```bash  
cd client  
npm install  # or pnpm install  
cp . env.example . env  
# Edit .env with your API keys  
npm run Dev  # Or pnpm dev  
```  
Access the app at: `http://localhost :30 00`

#### 2. Server Setup  
Navigate to the `server` directory:  
``` bash  
cd server  
pip install --user uv  
uv v env  
source . venv / bin / activate  # Linux/MacOS  
. \venv \ Scripts \ activate   # Windows  
uv pip instal - r requirements.txt  
cp env.example env  
Edit env with your keys  
uv run m ain.py  
```  

Access the server at: http:// localhost:8 0 80  

### Usage Steps  
1) Visit `http: //localhost: 3090`  
2) Input your BrowserBase and OpenAI credentials  
3) Click “Run Agent” to execute the automation task  
4) Review the session video after completion  
5) Customize agent behavior in `server /api / utils.py`  

---

#### API End Points  
| Endpoint | Method | Description |
|---------|--------|-------------|
| `/api/run-agent ` | POST | Execute automation task |
| `/ api/login-x ` | Post | Login to X account (once) |
| ` /api/session ` | GET | Retrieve session recording |
|` /api/live-view ` |GET | Get live session URL |

---

## 🗂️ Citation  
No citation information was provided in the repository.  

--- 

This project represents a practical implementation of autonomous AI agents interacting with social media platforms, leveraging modern web frameworks and browser automation tools.