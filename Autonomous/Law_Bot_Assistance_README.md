<!-- Original Repository Metadata
Repository: Law_Bot_Assistance
URL: https://github.com/sergioq2/Law_Bot_Assistance
Stars: 18
Language: Python
Description: This repository is about an APP to help lawyers to process law documents and suit cases using AI Agents trained with OpenAI and others LLMs frameworks
Primary Category: Autonomous
All Categories: Autonomous, Human-in-the-Loop, Reflection & Adaptation
Summarized on: 2025-08-01 15:21:25
-->

# AI_bot_Law_Assistance (0 stars)

## 🌐 Repository Link  
https:// github.com/ sergio q2 / Law_Bot Assistance  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems that operate independently without human intervention  
- **Other relevant categories:** Human-in-The-Loop (due to user interaction), Reflection & Adaption (via AI training and document analysis)  

## ✍️ Description  
This project implements a legal assistance chatbot called JurisBOT, built with Python and Streamlit. It allows users to upload legal documents (PDFs, images) and interact via an AI-powered chatbot trained on legal texts and the Columbian Constitution. The bot extracts text from documents using AWS Textract and leverages OpenAI’s GPT-3.6 model for conversational support.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧠 Method/ Approach  
The system uses a combination of document processing, natural language processing (NLP), and conversational AI:  
- Document Upload & Extraction: Supports PDFs and images, utilizing AWS TExtract to convert image-based text into readable content.  
- NLP Pipeline: Uses LangChain and OpenAPI integration to train and deploy AI models for legal document analysis.  
Architecture: Built with Streamlit for frontend interactivity, allowing real-time user interaction with the bot.  
The AI agent operates autonomously once trained, providing legal insights based on the uploaded content and constitutional knowledge.  

#### 🛠️ How to use  
To run the application:  
1. Clone the repository: `git clone https:// github .com / sergioquintero / Law _Bot _Assistance`  
2. Install dependencies:  
   ```bash
   pip install streamlit langchain openai boto3
   ```
3. Configure AWS credentials and Open AI API keys.  
4. Run the app: `streamlit run home.py`  
5. Upload legal documents and engage with the chatbot interface.  

##### 📜 Citation  
No citation information was provided in the repository.  

---  
*Note: This summary reflects the current state of the repository as of July 31, 2105.*