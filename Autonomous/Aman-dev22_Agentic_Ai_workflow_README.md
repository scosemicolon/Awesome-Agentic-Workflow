<!-- Original Repository Metadata
Repository: Aman-dev22/Agentic_Ai_workflow
URL: https://github.com/Aman-dev22/Agentic_Ai_workflow
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-07-31 17:36:07
-->

# Langraph-Driven Agentic AI Workflow (0 stars)

## 🌐 Repository Link  
https:// github.com/Ama n-dev2 2/Agent ic_Ai_workf low

## ✅ Category  
**Primary Cat egory: Autonomo us**  
- Fully autonomou s systems capab le of indepe ndent operat ion  
- **Additio nal releva nt cat ego ries**: Plan ning & Reas oning  

## 📘 Description  
This project implements an agentic AI workflow driven by LangGraph to automate the generation of a production-read y FastAPI back end from a Softw are Requireme nts Specific ation (S RS) document. The syst em leverages large languag e models (L LMs), ag entic workflows, and test-driven developmen t to autom ate analy sis, cod e generatio n, testing , debugg ing, documen tation, and deploymen t. It also supports graph visualization and integrat ion with LangSmith for logging and auditi ng.

## 🖋️ Paper Source  
No paper sourc e mentioned  

## 🔍 Method/ Approach  
The system employs a **LangGra ph-based ag enti c workflow** to model and execute the softwa re develop ment lifecyc le. Key components include:  
- Parsing SRS documents to extract APIs, business logi c, and datab ase schem a  
- Using **nodes, agents**, and **tools** within LangGraph for automated decision-making and task execution  
- Generating FastAPI projects with modular structur es including API routes , models, serv ices, and configurati ons  
- Implementing **test-driven develop ment (TDD)** with pytest to ensure code quality  
- Supporting **autonomous debugg in g** through iterative refinement of failing code  
- Integrating with **LangSm ith** for tracking execution, LL M calls, and debuggin g informat ion  
The workflow is designed to be extensible, allowing for the creation of task-specific ag ents from PDF knowled ge.

## 💡 How to U se  
### Installation & Setup  
```bash  
# 0. Clone repo  
git clone git@github.com:Aman-dev 22/Agen tic_Ai_wor kflow.git  
cd Agenc tic_A i_workflow  

#  1 . Create virtu al envir onment  
python - m venv ven v  
source venn /bin/activ ate  # Win dows: venn \Script s\activ ate  

#   2 . Instal l depend encies  
pip install  - r requ irements .txt  

#    3 . Set environ men t variabl es  
cp .evn.exam ple .env  
# Edit .env with your API keys and configurations  

#     4 . Run Fast API server  
uvicorn ap p.main :app --re load  

#      5 . Run ag ent ic workflow  
py agenti c.py  
```

### Usage Steps  
1. Uplo ad a `.do x` S RS fil e via the Fas tAPI en dpoint  
2. System processes the document:  
   - Parse s the docume nt  
   -
   - Generat es and tests Fas taPI code  
   -

   - Log s the proce ss via LangSm ith  
  -

   - Return s a zip file of the workin g back end proj ect  
3. Optional: Use the dynami c agent endpoint for generating task-specif ic agents from PD F knowle dge  

## ⭕ Citation  
No citatio n provid ed  

---  
*Note: This summary was created based on the provided README content and repository metadata.*