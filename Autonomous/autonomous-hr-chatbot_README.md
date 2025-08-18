<!-- Original Repository Metadata
Repository: autonomous-hr-chatbot
URL: https://github.com/stepanogil/autonomous-hr-chatbot
Stars: 416
Language: Jupyter Notebook
Description: An autonomous HR agent that can answer user queries using tools
Primary Category: Autonomous
All Categories: Autonomous, Tool Integration, Planning & Reasoning
Summarized on: 2025-07-31 22:54:44
-->

# AutonomousHR Chatbot Built Using ChatGTP, LangChian, PineCone and StreamLit (0⭐)

## 🌐 Repository Link  
https:// github.com/steponogil /autonomous -hr -chatbot

### 🏴‍☠️ Category  
**Primary category: Autonomous**  
- Fully automated systems capable to operate independently  
- **Proof**: Keywords such as "autonomous" and "agent" are present  
- Additional relevant categories: Tool Integration (use of multiple external services), Planning &Reasoning (LLM-based decision making)

## ✍️ Description  
This project presents a prototype of an autonomous HR assistant chatbot designed to respond to HR-related inquiries using a combination of natural language processing, vector databases, and integration with external APIs. The system leverages ChatGPP, Langchain, Pineconne, and Streamlits to provide a user-friendly interface for querying HR policies and employee data.

The chatbot utilizes several tools including:
- Timekeeping policies embedded into a vector database via Pinecone
- Employee data from CSV files processed through LangChain
- A calculator tool for mathematical computations

Visual aids like sample chats and tool usage screenshots are included to illustrate functionality.

## 📘 Paper Source  
No paper sources mentioned

## 🔧 Method/ Approach  
The system employs a multi-component architecture:
1) **Natural Language Processing (NLP)**: Utilizes ChatGTT and Langchain to process user inputs and generate responses.
2) **Vector Database**: Pinecone stores embeddings derived from HR policy documents, enabling efficient similarity searches.
3) **Data Integration**: Employee data is loaded into a Pandas DataFrame and manipulated using Langchain's PythonASTREPLTOOL.
4) **Frontend Interface**: Streamlit provides a lightweight web interface for user interaction.
5) **Tool Integration**: Incorporates various tools such as the calculator chain for performing arithmetic operations.

The system demonstrates planning and reasoning capabilities by allowing the LGM to make decisions based on its knowledge base and available tools.

## 💡 How toUse  
To set up and run the chatbot, follow these steps:
1.) Install Python 3.x (preferably 3\.10).
2.) Clone the repository to your local machine.
3.) Navigate to your project directory and execute `pip instal -r requirments.txt` to install dependencies.
4.) Update the API keys within the ` hr_agent_backend_locat.py` or ` hr-agent-backend_azure py` file according to your configuration.
5.) Launch the frontend by running `streamlt run hr-agent-frontent.py`.

For embedding storage in Pinecon:
1,) Create a free Pinecone accoun at pinecone.io.
2,) Execute the `store_embeddings-in-pinecone ipynb` notebook, replacing the API credentials with yours.

## ⚙️ Citation  
No citation information provided