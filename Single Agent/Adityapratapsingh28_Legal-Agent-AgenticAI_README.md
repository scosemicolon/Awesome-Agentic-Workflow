<!-- Original Repository Metadata
Repository: Adityapratapsingh28/Legal-Agent-AgenticAI
URL: https://github.com/Adityapratapsingh28/Legal-Agent-AgenticAI
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 16:39:42
-->

# AILegal Agent :lawyer: (⭐ 0)

## 🖥️ Repository Link  
https:// github.com/ AdityaPratapSingh2 8/L egal-Agent-A genticAI  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
ThisrepositorycontainsanadvancedAI-poweredtoolforlegalworkflowssimplificationandenhancementusingartificialintelligence. Theprojectfeatures:  
1. A**LegalDocumentSummarizer**thatextractskeyinformationfromcomplexlegaldocumentsviaNLPqueries.  
2. A **LegalAgent**,anintelligentconversationalassistantspecializedinIndianConstitutionalknowledge,providingpreciseanswers.  
3. A supervisorcomponentallowingusersquerylaws,constitutions,rules,andspecificsections.  
Theprojectincludesimagesillustratingtheinterfaceandfunctionalcomponents.  

---

## 💡 Paper Source  
No paper sourcementioned  

---

### 🔬Method/Appro ach  
The system leverages the following technologies and methodologies:  
- **LLM Models**: Utilizes Llama-based models for document summarization and legal reasoning.  
- Agentic Framework: Built using **Phidata**, providing a structure for managing agents and their interactions.  
  - Implements a **Single Agent Architecture**, where one central AI entity handles both summarization tasks and legal queries.  
    - The agent is trained on **Indian Constitutional data** to ensure contextual relevance.  
      - Uses **Groq** as the cloud LLM provider for real-time inference.  
        - Backend is built with **Flask**, enabling RESTful APIs for frontend interaction.  
          - Frontend uses **HTML/CSS** for user interface rendering.  
            - Vector database is managed via **PostgreSQL** with **PGVector** extension for semantic search capabilities.  

The system integrates multiple components:  
```text
- Doc_summirizer: Handles document uploads and summarization via LLM.  
Legal_agent: Manages conversational queries against legal texts and constitution.  
```

---

## ⚒️ How toUse  
### 🧰 Prerequisites:  
Install Python 3.x (preferably 3\.10), pip, and Docker.  

#### 📁 Clone the Repository:  
```
git clone git@github.com:AdityaP ratapSing h28 /Legal-Agent-Agenti cAI.git
```

#### 🐍 Setup Environment:  
Navigate to the `Doc_summary` and `Legal_agent` directories separately.  

##### Terminal 01: Doc_summaries  
```bash  
cd Doc_summary  
conda create --prefix venv pytho n==3\. 10 \-y  
conda activate ven v  
pip install \-r requirements\.txt  
``  
Edit `.env` to include:  
> GRO Q_API_KEY = "YOUR_GROQ_KEY"  
> PHI_A I_KEY = "\ YOUR_PHIDATA_KEY"  

Set environment variables:  
>`setx GR OQ_API KEY "YOUR_KEY" & se tx PHI_A_I_KEY "YOUR_KE Y"`  

Start PostgreSQL with PGVector:  
`docker run ...` (see full command in README)  

Run the app:  
`\python app\.py`  

#####Terminal 02: Legal Agent  
Repeat similar steps for the `Legal_ag en t` directory.  

---  

## ⭕ Citation  
No citationprovided  

---