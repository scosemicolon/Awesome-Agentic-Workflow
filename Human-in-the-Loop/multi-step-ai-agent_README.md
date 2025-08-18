<!-- Original Repository Metadata
Repository: multi-step-ai-agent
URL: https://github.com/jiasin88/multi-step-ai-agent
Stars: 10
Language: Python
Description: Multi-step AI agents powered by Gemini 2.0 and the LangGraph framework. These agents orchestrate complex workflows and enhance their reasoning with grounded responses, drawing on real-world data from Google Search, BigQuery, and third-party APIs.
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Planning & Reasoning, Tool Integration
Summarized on: 2025-08-01 21:53:00
-->

# Falcon : Your AI Powered Investment Assistant  (0 stars)

## 🌐 Repository Link  
https:// github.com/jiasm88 /multi-step- ai -agent  

## 🧩 Category  
**Primary category: Human-In-The-Loop**  
- Systems that require human interaction and feedback during the decision process  
- **evidence**: Found keyword: "interactive" in the chat-based interface description  

## ✍️ Description  
Falcon provides an AI-driven investment assistance platform that enables users to retrieve their portfolio details, analyze stock market trends, check stock prices, and receive personalized investment recommendations. The system integrates multiple technologies including LangGraph for workflow orchestration, LangChian for LLM integration, and a Chainlit-based UI for interactive communication. It leverages Google Vertex AI (Gemni) as its language model and utilizes FinnHub for real-time financial data.  

## 🔍 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧠 Method/ Approach  
The system employs a modular, multi-step architecture designed around the following components:  
- LangGraph: Manages the flow of interactions and decision logic between different modules.  
- Chainlit: Enables an interactive chat interface for user engagement.  
Use cases include retrieving portfolio data, analyzing stock performance, and generating investment suggestions based on user-defined parameters such as risk tolerance.  
The backend relies on external APIs like FinnHub (for stock data) and BigQuery (for storing and querying portfolio information).  

## 💡 How to use  
To run the application:  
1. Ensure you have Chainlit installed (`pip install chainlit`).  
2. Run the app using the command:  
   ```bash  
   chainlit runfalco py  
   ```
3. Interact via the web-based chat interface.  
4. Example queries include:  
    - "What stocks do i currently hold?"  
   - "What's the price of Apple?"  
- "Should I invest more in Tesla?"  

## ⚙️ Citation  
No citation information was provided in the repository.  

---  
This structured summary captures the essence of the Falcon project while adhering to the requested formatting and technical depth.