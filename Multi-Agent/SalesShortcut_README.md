<!-- Original Repository Metadata
Repository: SalesShortcut
URL: https://github.com/merdandt/SalesShortcut
Stars: 19
Language: Python
Description: Multi agent system
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 14:52:28
-->

# 🌟 SalesShortcut (0 stars)

## 🌐 Repository Link  
https:// github.com/ merdant/Sales Shortcut  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous AI entities collaborating to perform tasks like lead discovery, research and outreach  
- Evidence: Found keywords such as `multi-agent`, `agents`, and `orchestrator`  
- Additional relevant categories: **Autonomous**, **AI/ML**, **Sales Automation**

## 📘 Description  
SalesShortcut provides an AI-powered SDR (Sales Development Representative) agent system designed for automated sales operations. It uses a multi-agent architectural framework to handle lead generation through geographic targeting, business research, personalized proposal creation, and multi-channel outreach (phone and email). The system includes a web UI for monitoring, along with integration with Google APIs, ElevenLacs for voice calls, and BigQuery as its database. An architecture diagram is included to illustrate the interaction between services.

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README or documentation.

## 🔍 Method / Approach  
The system employs a **microservices-based architecture** composed of five core components:

1. **Lead Finder** – Uses Google Maps for discovering potential business targets.
2. **SDR (Sales Developer Representative) Agent** – Acts as the central orchestrator managing research, outreach, and proposal generation.
3. **Research Lead Agents** – Specialized agents handling different aspects of lead analysis (e.g., competitor research, review analysis).
4. **Proposal Generator & Draft Writer** – AI-driven modules creating tailored proposals and draft content.
5. **Outreach Agents** (including Phone Call and Email Tools) – Manage communication channels with prospects.
6. **GmailPubSub Listener** – Tracks email responses for engagement tracking.
7. **UI Client** – Provides a web interface for system control and monitoring.

The system integrates with various external APIs (Google Maps, Gmail, Eleven Labs), utilizes **Gemini 2.x models** for AI processing, and stores data in **BigQuery** for analytics. Communication between agents is facilitated by **WebSocket** for real-time interaction.

## ✅ How to use  
### 0. Prerequisites  
Ensure you have:
- Python version 3.x
- Google account with access to Google Cloud Platform (BigQuery, Maps, etc.)
- API keys for required services (Google, ElevenLab, SMTP, etc.)

### Ⅰ. Clone the Repository  
```bash  
git clone https:// github. com/ merdan t/SalesShortc ut  
cd SalesShortc u  
```

> Note: Replace `<repository-url>` with the actual GitHub link.

### ². Configure Environment Variables  
Copy and edit the `.env.template` file to set up your API secrets:

```bash   
cp config. template .env  
nano .env   
```

Example configuration:
```env  
GOOGLE_AP I_KEY= your_google_api_ key_here  
GOOGL_E_MAPS_AP I_K EY= your_maps_api_k ey_here  
ELEVE NLABS_API_KEY = your_elev enlabs_key_h ere  
...  
```
### ³. Install Requirements  
Install all dependencies:

``` bash  
pip install --no-cache-dir -r requir ements.txt  
````

Or install per-service dependencies:

```
pip install r lead_finder/requi rements.txt  
pip instal l -r sdr/requirem ents.txt  
... etc.  
```.

## 🖋️ Citation  
No citation information was provided in the documentation.