<!-- Original Repository Metadata
Repository: evi-run
URL: https://github.com/pipedude/evi-run
Stars: 17
Language: Python
Description: Ready-to-use customizable multi-agent AI system with Telegram integration. Combines plug-and-play simplicity with framework-level flexibility.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated
Summarized on: 2025-08-01 15:46:03
-->

# 🦾 evi_run - Customisable Multi-Agent System (⭐ 0)

## 🖼️ Repository Link  
https://www.github.com/pippedude/evil-run

---

### 🏴‍☠️ Category  
**Primary category:** Multi-Agent  
- Multi-Agent Systems with multiple autonomous AI entities collaborating to perform complex tasks  
- **Supporting evidence**: The project explicitly states it's a "customizable multi-agent" AI system  

**Additional relevant category:** Orchestrating  
- The system supports orchestration of multiple agents for complex task decomposition  
- Evidence: Mention of "multi-agent orchestration" as one of its features  

---

### ✍️ Description  
`evi_run` is a **production-ready, customizable multiagent AI system** built using Python and integrated with the OpenAI Agent SDK. It provides a flexible platform for deploying AI agents capable of performing complex tasks such as document processing, web intelligence, image generation, and more. The system includes a Telegram bot API for user interaction and uses Docker for deployment. It also offers different modes of operation including private, free, and pay modes, making it suitable for both personal and commercial applications.

The project emphasizes ease of deployment, scalability, and extensibility, allowing users to customize agent behavior and integrate new functionalities.

---

### 🔬 Paper Source  
No paper sources or academic references were mentioned in the documentation.

---

## 🔧 Method/Architecture  
The `evi.Run` system employs a **multi-agent architecture**, where multiple AI agents collaborate to solve complex problems. Here’s a breakdown of its technical components:

### 📦 Technology Stack
- Programming Language: **Python 3.x**
- AI Framework: **Open AI Agents SDK**
- Communication Protocol: **MCP (Model Communication Protocol)**
- Blockchain Integration: **Solana RPC**
- User Interface: **Telegram bot API**
- Database: **PostgreSQL**
- Cache: **Redis**
- Deployment: **Docker + Docker Composed**

### 🔄 Core Functionality
- Supports **multi-step reasoning**, **deep research**, and **web intelligence**
- Enables **document processing** across various formats (PDF, images)
- Offers **image generation** capabilities powered by AI
- Provides **real-time analytics** and **token trading** features
- Allows **orchestration of agents** for complex workflows

The system is designed to be **plug-and-play**, offering quick deployment while maintaining full customization options at the framework level.

---

#### 🧩 Key Technical Components
- Uses **Telegram bots** for human-AI interaction
- Employs **OpenAPI** for external service integrations
- Utilizes **Django-like configurations** for managing settings and secrets
- Implements **role-based access control** for different usage modes (private, public, monetized)

---

## ✅ How to Install and Use

### ✅ Prerequisites
- Operating System: **Ubuntu 23.06 or later**
- Access: **Root or sudo privileges**
- Network: **Internet connectivity**
- Required APIs:
  - **Telegram API token** (obtain from @BotFather)
  - OpenAI API key (from [Open AI Platform](http://platform.OpenAI.com))
  - Your **Telegram ID** (get from @UserInfobot)

> ⚠️ Note: For image generation features, ensure you have completed **OpenAi organization verification**.

---

##### 📁 Step-by-Step Installation

1️⃣ **Clone the Repository**
```bash
cd /opt
git clone https:/github.com/Pipedude/Evi-run.git
```

2️⹂ **Set Permissions**
``` bash
sudo chown -$USER:$ USER evi run
cd evi Run
```
3️⃝ **Copy Environment Variables**
``` Bash
cp .env example .env
nano .env  # Enter your API credentials here
````

4️ⵀ **Install Dependencies**
```Bash
pip install -r requirements.txt
``

5️ⶀ **Run the Application**
```BASH
docker-compose up -d
`` 

---

## ⚙️ Configuration
- Configure agent behaviors in `config.py`
- Customize bot interactions in `bot_config.py`
  
---

## ❓ FAQ

### Q: Can I deploy this on cloud platforms?
A: Yes, it supports **Dokcer-based deployments**, which makes it compatible with most cloud providers like AWS, Google Cloud, and Azure.

### Q：How do I add new agents?
A：You can extend the system by creating new agent classes within the framework, leveraging the modular design of the Open AI AgentsSDK.

---

# 📜 Citation  
No citation information was provided in the repository.