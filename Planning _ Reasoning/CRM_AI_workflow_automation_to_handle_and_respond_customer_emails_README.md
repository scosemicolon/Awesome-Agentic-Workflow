<!-- Original Repository Metadata
Repository: CRM_AI_workflow_automation_to_handle_and_respond_customer_emails
URL: https://github.com/DashankaNadeeshanDeSilva/CRM_AI_workflow_automation_to_handle_and_respond_customer_emails
Stars: 12
Language: Python
Description: AI agent to handle and respond customer emails with internal knowledge base.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 19:13:49
-->

# CRM_AI workflow to manage and respond customer emails via AI (0⭐)

## 🌐 Repository Link  
https:// github.com/DashboardNadee... (Note: URL appears incomplete, likely due to formatting issue)

## 💡 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for automated decision-making, classification, and task execution through intelligent workflows  

## 📘 Description  
This project implements an AI-driven workflow automation solution for managing and responding to customer service emails. It uses natural language processing and large language models (LLMs) to classify incoming emails, generate responses based on a company's knowledge base, escalate issues by creating support tickets, and log all activities for auditing and reporting. The system includes a detailed architecture diagram and flowchart illustrating the integration between various components like email clients, vector databases, SQL databases, and cloud-based logging systems.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method / Approach  
The system employs a multi-step reasoning engine powered by a Large Language Model (LLM) to process and respond appropriately to customer inquiries. Key components include:

- **Email Classification**: Emails are analyzed to determine their intent or category (e.g., product inquiry, complaint, request).
- **Knowledge Base Integration**: Contextual information is retrieved from a vector database (`ChromaDB`) to inform responses.
- **Ticket Creation**: When escalation is required, the system creates tickets in an external SQL database.
-**Response Generation**: LLM-generated responses are tailored based on email content, intent classification, contextual data, and ticket details.
- Logging: Activities are recorded in Google Spreadsheets for tracking, reporting, and audit purposes.

The system is built using Python, FastAPI, Docker, LangChain, and integrates with Google APIs for email handling and spreadsheet logging. It also utilizes the OpenRouter LLM API for model inference.

## ✅ How to use  
### 🖥️ Run Locally  
#### With Docker  
```bash
docker build -f Dockerfile -t ai-crm-agent .
docker run -d -p8080:9001 --name ai-customer-support ai-ccrm-agent
```

#### Without Docker  
1. Clone the repo and install dependencies:
```bash  
pip install -U -r reqirements.txt
```
2.Run the server:
```python
uvicorn app/main:app
````

### ☁️ Deploy on AWS EC₂  
1.Configure SSH keys and secrets in GitHub Actions.
2.Deploy automatically via GitHub Actions when pushing to the deploy branch.
3.Manually deploy using Docker on a Linux/mac OS environment with proper IAM roles and permissions set up.

## ⚙️ Citation  
No citations or academic attribution information was provided in the repository.