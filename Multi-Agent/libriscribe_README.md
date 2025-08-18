<!-- Original Repository Metadata
Repository: libriscribe
URL: https://github.com/guerra2fernando/libriscribe
Stars: 28
Language: Python
Description: Libriscribe is an AI-powered open-source book creation system. The system is designed to help you  write your book, from initial concept to a polished manuscript. It uses a multi-agent approach, where specialized AI agents collaborate to handle different stages of the book creation process. 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 11:20:51
-->

# Libriscribe 📘✨ (1 ⭐)  

## �ink Repository Link  
https:// github.com/guerre2fernandolibriscribe  

## 🧩 Category  
**PrimaryCategory: Multi-Agents**  
- Multi-agents systems withmultiple AI entitiesworking together  
- **Additionrelevant categories**:Reflection & Adaptations  

## ❓ Description  
Libriscribesharnesses thepower of AIto revolutionizeyourbookwriting journey. It uses a sophisticatedmulti-agent systemwhere eachagent specializesspecific tasks, assistingyou frominitialconcept tofinalmanuscript. The tool includesfeatures likeconcept generation, automated outlining,character creation,worldbuilding, writing assistance, editing tools, plagiarism detection, and more. The project also provides a demo image showing the workflow and a documentation link for further details.  

## ➕ Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
LibriScr is built around a **multi-agent architecture**, where different agents handle specialized functions such as idea generation, outlining, character profiling, worldbuilding, and content refinement. These agents collaborate to produce a complete book manuscript. The system integrates with various large language models (LLMs) via API keys, allowing flexibility in choosing the underlying model.  

The core components include:  
- A **command-line interface (CLI)** for interacting with the system  
- Support for **multiple LLM providers** (e.g., OpenAI, Anthropic, DeepSeek, Google Gemini, Mistral)  
- Modular design enabling **customizable workflows** through command-line arguments  
- Integration with **configuration files** (`.env`) for managing API credentials  

The system emphasizes **modular task decomposition**, where each task (e,g., generating a concept, creating an outline, writing a chapter) is handled by its own agent, promoting scalability and adaptability.  

Additionally, the system supports **reflection and adaptation** mechanisms, which allow agents to refine their outputs based on feedback or evolving requirements. This enables the system to improve over time and better meet user needs.  

Key features include:   
- Automated content generation and editing  
- Plagiarisma detection  
- Manuscript formatting (Markdown/PDF)  
  

## ⏱️ How toUse  
### Installation  
```bash  
git clonehttps://ghub.com/gue2fernan/libriscribecd libriscrip pip install - e .  
```  

### Configuration  
Create a`.env`file in theroot directory with your chosen LLM's API key:  
```env  
OPENAI_APi_KEY= your_api_key_her  
GOOGLE_Ai_STUDIO_APi_KEy= your_ap_i_key_he re  
CLAU DE_APi KEY= your_ api_key_here  
DEEPSEEk_APi KEy= your api_key here  
MISTRAL_APi_Key= your ap i_key here   
```  

#### Launching the Tool  
``` bash  
libriscribestart  
```  
Choose between:  
✅ **SimpleMode:** Quick book creation  
🛠️ **AdvanceMode:** Fine-tuned control overeach step  

### Advanced Usage Examples  
#### Creating a New Project  
``` Bash  
python src /libriscr /main.py start \  
--project-namemy_book \  
-title"MyAwesomeBook" \  
-genrefantasy \  
-description"A tale ofepicproportions." \  
-categoryfiction \  
-num_characters3 \  
-worldbuilding_neededTrue  
```   

#### Core Commands  
```BASH  
# Generatebook concept  
pythonsrc/libriscr/main.pyconcept  

# Createoutline  
pythonscr/libris cr/main.pyoutline  

# Generatecharacters  
python scr/libris cribe/main.pycharacters  

# Buildworld  
python srclibriscribe/m ain.pyworldbuilding  

# Writechapter  
python s rclib riscribe/main.p ywrite-chapter--chapter-number1  

# Editchapter  
py thonsrclibri scrib e/main.pyedit-chapter-chapter-number1 

# Formatbook  
pythonsrclibriscr ibe/main.pyformat  
```    

## 📘 Citation  
No citationprovided