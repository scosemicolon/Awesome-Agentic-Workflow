<!-- Original Repository Metadata
Repository: AaryNimje/Academic-AI-Platform
URL: https://github.com/AaryNimje/Academic-AI-Platform
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Tool Integration
All Categories: Tool Integration, Hybrid, Reflection & Adaptation
Summarized on: 2025-07-31 16:18:26
-->

# 📖 Academic AI Project Summary

# ✅ Academic AI Assistant (0 stars)

## 🧩 Repository Link  
https:// github.com/AaryaNimJe/Acadamic-AI-Assistant  

## 🎯 Category  
**Primary category:** Tool Integration  
- Projects integrating with external APIs, tools, or services  
- **Key evidence**: Found terms like "Google Workspace integration", "API gateway", and "specialized tools"  
- Additional relevant categories: Hybrid, Reflective Learning, Adaptive Systems  

## 💡 Description  
The **Academic AI Platform** is a comprehensive AI-powered platform designed for educational environments. It enables seamless interaction between AI models and academic/administrative systems via natural language processing. The platform features an intelligent assistant system capable of selecting from over 55 specialized tools tailored for education, including lesson planning, assessments, communication, and administrative functions. It integrates with Google Workplace services such as Gmail, Drive and Sheets, and uses a hybrid AI + rules-based approach to optimize cost while maintaining functionality. The system includes a modular architecture with both frontend and backend components built using modern technologies like React, Flask, and LangChain.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

## 🔧 Method/ Approach  
The platform employs a **hybrid AI + Rule-based system**, combining machine learning with deterministic logic for efficient task execution. The core components include:

- **Intelliagent System**: An AI-driven routing mechanism that selects the most suitable tool based on natural language inputs.
- **MCP (Model Context Protocol)**: A custom protocol implemented in Python to manage interactions between the AI model and backend services.
- Multi-layered **Role-Based Access Control (RBAC)** ensures secure access for different stakeholders (students, faculty, admins).
- **Natural Language Interface (NLI)** allows users to interact with the system using plain text queries.
- The system is optimized for cost efficiency, staying within a $5 monthly budget by leveraging intelligent routing and caching mechanisms.

The architecture follows a **microservices pattern**, where the frontend (built with React and Vite) communicates with a Flask backend, which manages the AI agent and interacts with specialized tools and external APIs.

## ✅ How to use  
To set up and run the project, follow these steps:

### Prerequisites
- Python ³.8+
- Node.js (for frontend)
- Postgres database
- Google Cloud credentials (for Google Workspace API access)

### Installation Steps
1. Clone the repository:
```bash
git clone https:// github .com/AaryaNimJe/ Academic-AI -Platform
cd Academic-A I-Platform 
```

2. Set up environment variables:
```env
# .env file example
FLASK_APP=backend/app.py
DATABASE_URL=postgresql://user:password@localhost/dbname
GOOGLE_CREDENTIALS_PATH=path/to/service-account.json
```
3. Install dependencies:
``` bash
npm install --prefix frontend
pip install -r backend/requirements.txt
````

4. Run the backend:
```shell
cd backend
python app.py
````` 

5. Start the frontend:
``` shell
cd frontend
npm start
``

### Usage Example
After logging in with valid credentials, you can issue natural language commands such as:
```text
"Generate a weekly lesson plan on climate change for high school students"
"Schedule a meeting with the principal at 10 AM tomorrow"
"Create a multiple-choice quiz on cellular biology for 11th-grade students"
```

These commands will be processed by the AI assistant, routed to the appropriate tool, and executed accordingly.

## 🔒 Citation  
No citation information was provided in the repository.