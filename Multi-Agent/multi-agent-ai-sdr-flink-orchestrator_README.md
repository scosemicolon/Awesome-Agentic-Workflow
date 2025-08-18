<!-- Original Repository Metadata
Repository: multi-agent-ai-sdr-flink-orchestrator
URL: https://github.com/thefalc/multi-agent-ai-sdr-flink-orchestrator
Stars: 26
Language: Python
Description: Demo application for an event-driven multi-agent system for handling lead processing using an orchestrator built in Flink
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated, Planning & Reasoning
Summarized on: 2025-08-01 11:59:36
-->

# Multi-Agent AI SDC for LeadProcessing (0⭐)

## 🌐 Repository Link  
https:// github.com/thelfalc/multia gent-ai sdr flink orchestrator  

## 🧩 Category  
**PrimaryCategory: MultiAgent**  
- Multi-agentsystems with multipleAI entities workingtogether  
- ** Evidence**: Foundkeywords:multi-agent, agents, AI-basedSDR, orchestrate, event-driven  
- Additionalrelevantcategories: Orchestrat ed, Planning&Reasoning  

## ✍️ Description  
Thisproject implements a multi-agent AI system for Sales Development Representative (SDR) workflows. It leveragesMicrosoftAutogen,AzureOpenAI,Confluen tCloud, andApacheFlink to createanevent-driven, orchestrated system for automatedleadprocessing. The system includes several specialized agents handling tasks like lead ingestion, scoring, outreach, and nurturing. Anarchitecturaldiagramillustrates the interaction between agents via eventstreams inConflunetCloud.  

## 🔍 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
The system employs a **multi-agent architecture** where each agent is a microservices-based component responsible for specific tasks in the sales lead lifecycle. Key components include:  

- **Lead Ingest ion Agent**: Captures and enriches leads from sources like webforms and Salesforce.  
- Lead Scor ing Agent: Scores leads and determines next steps.  
 - Active Outreac h Agent: Generates personalized emails to book meetings.  
  - Nurture Campaig n Agent: Designs email sequences based on user behavior.  
   - Send Email Agen t: Handles email delivery (currently simulated).  

Data flows through **Conflue ntCloud** as the event stream backbone, while **ApacheFlin k** orchestrates communication between agents and processes events in real time. The **web application** serves as a front-end interface for submitting leads, storing them in MongoDB, and triggering the multi-ag ent workflow.  

The system relies on **LLMs** (via Azure Open AI) for content generation and decision-making, making it a hybrid of traditional data pipelines and modern AI capabilities.  

 ## 🛠️ How toUse  
### Prerequisites  
- Node.js v2 2. 5. 1 or higher  
- Python 3 .10 or higher   
- Confluen ts Cloud account  
- Azure OpenA I API key  
- MongoDB account  

### Setup Steps  
1. Clone the repo:  
```bash  
git clone git@github.com:thefalc /multi-agent- ai-sdr-f link-orche strator.git  
```  

2. Set up MongoDB:  
- Create a database named `stratu sdb`  
- Ensure the `leads ` collection exists  

3. Configure the web applicatio n:  
   ```bash  
   cd web-applic ation  
   touch .env  
   echo 'MONGO DB_URI= mongodb+srv: //USER:PASSW ORD@CLUST ER_URI/? retryWrites =true&w= majorit y&appN ame=REPL ACE_ME' > .env
   npm install  
   npm run dev  
   ```

4. Access the web app at http://localhost :30 00 and submit a lead to trigger the workflow.  
5. Set u p Conflue nts Cloud integration (details not fully documented in the README).  

## ⚙️ Citation  
No citation provid ed