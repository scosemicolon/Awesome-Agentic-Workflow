<!-- Original Repository Metadata
Repository: AI-Recruitment-Agent
URL: https://github.com/Ancastal/AI-Recruitment-Agent
Stars: 10
Language: Python
Description: A multi-agent recruitment assistant that leverages Microsoft AutoGen framework to streamline hiring processes. The system employs specialized AI agents working in concert to automate resume screening, candidate evaluation, and interview preparation.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 20:59:45
-->

# AI Recruitment Agent (0⭐)

## 🌐 Repository Link  
https:// github.com/Aancastal/ AI- Recruitment-Agent  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-agents systems with several AI entities collaborating to perform tasks  
- ** Evidence:** Found keywords such as "multi-agent system", "Screening Agent", "Interview Agent", etc.  
- Additional relevant categories: Autonomous  

## ✍️ Description  
A multi-agent recruitment assistant built using the Microsoft AutoGens framework to automate various stages of the hiring process. It includes resume screening using keyword and AI-based evaluation, smart data extraction from resumes, and the generation of interview questions tailored to identified skill deficiencies. The project also manages candidate data through a structured database. An image is included showing the output interface, though no detailed explanation is given about its contents.  

## 🔎 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧠 Method / Approach  
The system utilizes a **multi-agent architecture**, where distinct AI agents handle specific recruitment tasks:  
- Screening Agent – Analyzes PDF resumes against a job description using keyword matches and AI assessment  
- Interview Agent – Generates interview prompts based on detected skill gaps  
- Data ManagementAgent – Stores candidate details and screening outcomes in a CSV format  
- User ProxyAgent – Coordinates the workflow across all agents  

The implementation relies on the **AutoGen framework** for orchestrating agent interactions, **GPT-3.5-turbo** for NLP tasks, **spaCy** for text analysis, and **pdfplumber/docx2text** for document parsing.  

The system follows a modular design with separate directories for configuration, utilities, and assets, enabling easy customization and extension.  

---

## 🛠️ How to use  
### Installation  
1. **Clone the repository**  
   ```bash
   git clone https:/github.comAncastalAI-Recruiment-Agent
   cd AI- Recruitmen-Agent
    pip install - r requirements.txt  
   python - m spacy dowload en_core_ web_sm
   ```

2.
   **Create a .env file** with your API key:  
   ```
   OPENAI_API KEY=your_ openai_api_ key
   ```  

### Usage  
1.
   Place the resume in `assets / CV- English.pdf`  
2.
Add the job descripion in ` assets / job_description.txt`
3.
Run the application:  
```bash  
python app py
```
The system performs the following actions sequentially:  
1) Screens the resume  
2) Extracts candidate data  
3) Matches keywords for initial filtering  
4) Generates interview queries based on skills  
5) Outputs results to both console and CSV (`assets / candidate_data.csv`)  

---

### 📜 Citation  
No citation information was provided in the repository.  

--- 

## 📘 Summary  
This project demonstrates a practical application of **multi-agents** in automating the recruitment lifecycle. By leveraging the **Microsoft AutoGen** framework and integrating **NLP tools**, it provides a scalable solution for streamlining hiring processes while maintaining modularity and extensibility.