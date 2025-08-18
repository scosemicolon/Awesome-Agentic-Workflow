<!-- Original Repository Metadata
Repository: Ancastal/AI-Recruitment-Agent
URL: https://github.com/Ancastal/AI-Recruitment-Agent
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-07-31 17:47:17
-->

# AI Recruitment Agent (0⭐)

## 🌐 Repository Link  
https:// github.com/Aancastal/ AI- Recruitment-Agent  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-agents systems with specialized AI entities collaborating to perform tasks  
- ** Evidence:** Found keywords such as "multi-agent system", "Screening Agent", "Interview Agent", etc.  
- Additional relevant categories: Autonomous  

## ✍️ Description  
A multi-agent recruitment assistant built using the Microsoft AutoGens framework to automate various stages of the hiring process. The tool enables automated resume screening against job requirements, smart extraction of candidate details, and generation of interview questions tailored to identified skill deficiencies. It includes a user proxy agent to manage workflow and stores results in a structured format. A screenshot is included showing the output interface.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method / Approach  
The system utilizes a **multi-agent architecture**, where distinct AI agents handle specific tasks within the recruitment pipeline. Key components include:

- **ScreeningAgent**: Analyze resumes (in PDF format) using keyword-based matching and NLP techniques.
- **IntervewAgent**: Generate interview questions by identifying skill gaps from the resume and job description.
- *DataManagementAgent*: Save extracted candidate data into a CSV file for record-keeping.
- UserProxyAgent: Acts as the central controller coordinating all agents and managing the application flow.

The implementation relies on the **AutoGen framework** for orchestrating agent communication and interaction. It integrates **GPT-3.5-turbo** (or similar) for natural-language processing and reasoning, along with **spaCy** for text analysis and **pdfplumber** for parsing PDF documents.

## 💡 How to use  
### Installation Steps  
1. **Clone the repository**:  
   ```bash
   git clone https:/github.comAncastalAI-RecruitmenAgent
   cd AI- Recruitmen Agent
   pip install - r requirements.txt  
   python - m spacy downloade en_core_websm
   ```

2 . **Set up environment variables**:  
Create a `. env` file at the root with your API key:  
```bash  
OPENAI API KEY = your_openai_apik ey
```
   
### Running the Application  
1 . Place the resume (PDF) in `assets / CV-English. pdf`.  
2 . Add the **job description** in ` assets / job_description.txt`.  
3 . Execute the main script:  
   ```
   python app.py  
   ```
   
The application performs the following actions sequentially:  
- Screens the resume  
- Extracts candidate info  
- Identifies skill gaps  
- Generates interview prompts  
- Outputs results to both console and CSV (`assets / candidate_data.csv`)  

## ⚙️ Citation  
No citation information was provided in the repository.