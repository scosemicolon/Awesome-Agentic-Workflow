<!-- Original Repository Metadata
Repository: AgenticAppBuilder
URL: https://github.com/arunpshankar/AgenticAppBuilder
Stars: 5
Language: Python
Description: A multi-agent system that collaboratively ideates and constructs lightweight web applications, leveraging a curated set of public APIs.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Tool Integration
Summarized on: 2025-08-02 03:59:44
-->

# AgENTICAPPBUILDER (0⭐)

## 🌐 Repository Link  
https:// github.com/ar unpsh ank ar/Ag enticAppBuilder  

## 🧩 Category  
**Primary Categor y: Multi-Ag ent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evidenc e**: Found k eywords: multi-ag ent, ag entic, ag ents  
- Additional relev ant categori es: Tool Integ ration  

## ✍️ Description  
Agentic App Builder is a multi-agent framework that enables the ideat ion and construction of lightweight web applicati ons using a curated s et of public API s, powered b y Google Cloud Platfor m and Gemini AI. The syste m supports dynamic app developmen t through collaborativ e ag ent interactions, allowing users to ideate appl ication ideas, delegate task s, and integ rate APIs efficiently. It includes a pre-selected API library and an extensib le design for adding new APIs or enhancing agent capabilitie s. The project features a Streamlit-based UI and integrates with Gemini and S erpApi services.

## 📘 Paper Source  
No paper sourc e mentioned  

## 🔧 Method / Approach  
Ag ent ic App Build er employs a multi-ag en t archit ecture where various AI agents collaborate to ide ate and build web applications. The sys tem leverages G oogle Cloud Platf orm (G CP) and Gem ini’s generative A I capabilities to automate and enhance the application develop ment process. Key components include:

- **Multi-Agent Collaboration**: Multiple agen ts work together to ideat e, plan, and execute tasks.
- API Integration: Pre-curated APIs are integrated into the system for use in application development.
- Dynamic Workflow: The system dynamically creates application ideas and workflows based on selected APIs.
- Streamlit UI: A user-friendly interface built with Streamlit allows users to interact with the system and view results visually.
- Configuration via YAML: API keys and other settings are managed through a YAML configuration file (`api.yml`).  

## 💡 How to Us e  
### Prerequisites  
- Python 3 .8 or hig her  

### Setup Steps  
1. Clone the repo:  
   ``` bash
  	git clone https ://github.com /arunp shankar /AgenticAp pBuilder.git  
  	cd AgenticAp pbuilder  
  	```
   
2. Create and activate a virtual environment:  
    - Windows:  
      ``` bash  
      venv \Scripts \activate  
      ```
    - macOS/Linux:  
        ``` bash   
        source v env /bin/activate  
        ```
        
3. Upgrade pip:  
     ``` bash    
     pip install –upgrade pip  
     ```
     
4. Install dependencies:  
         ``` bash      
         pip install −r requirements .txt  
         ```
         
5. Set environment variables:  
          ``` bash           
          export PY THONDON TWR ITEBYTECO DE=1 PYP THONPATH =$PY THONPA TH:.  
          ```
          
6. Configure API keys:  
           - Create `credentials /api.yml`:  
             ``` yaml  
             GO OGLE_API_KEY : your_g emini_api_k ey  
             SERP_ API_KEY : y our_serp api_api_ke y  
             ```
             
7. Run the application:  
              ``` bash                
              streamlit ru n src /workflow /app.py  
              ```

### Usage Examples  
- Access the landing page to see preloaded APIs and start the ide ation process.  
- Click the "I deate" butt on to randomly select 3−4 APIs and trigger the Ideation Agent.  
  - The Ideation Age nt generates application idea s based on sele cted APIs.  
  
## 🎯 Citation  
No citation provid ed