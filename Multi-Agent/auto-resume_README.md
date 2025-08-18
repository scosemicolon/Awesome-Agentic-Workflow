<!-- Original Repository Metadata
Repository: auto-resume
URL: https://github.com/lokhiufung/auto-resume
Stars: 11
Language: Python
Description: Build your resume one and only once. An experimental project to use chatGPT multi-agent system to tailor content in your resume for any jobs.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Hybrid
Summarized on: 2025-08-01 20:33:00
-->

# Build你的简历一次 ONLY!!(0 ⭕)

## 🌐 Repository Link  
https:// github.com/ lokhi ufung/auto -resume  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- ** Additionalrelevantcategories**: Hybrid,SystemsEngineering,Reflection&Adaptation  

## ✍️ Description  
Thisproject providesanautomatedresumegenerationtoolthat leveragesChatGPTto createjob-tailoredresumesfroma base resume.The tool aims to improvethe interviewconversionratebyincorporatingrelevantkeywordsandexperiencesthat alignwiththejobdescription. It supportsbothcommand-lineautomationandawebinterfaceforversioncontrolandmanualcuration. The system includesmultipleagentsforJD parsing,keyword injection,skill enhancement, andexperience refinement.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
The system employs a multi-agent architecture to automate and refine resumegenerations:  
1. **JD Parsing Agent**: Extracts job titles, skills, andrelevantkeywords from job descriptions.  
2. **Keyword Injecting Agent**: Enhances user experiences by integrating extracted keywords.  
3. **Skill InjectingAgent**: Refines experiences by adding required skills from the job posting.  
4. **Experience EnhancingAgent**: Further optimizes experiences for alignment with job requirements.  

The system operates in two modes:  
- A **hybrid approach** combining automation with manual curation via a Dash web interface.  
- An **autonomous CLI-based workflow** for quick resume generation using pre-configured tools and APIs.  

It uses SQLite for resume versioning and relies on OpenAI API for natural language processing tasks.  

---

## 🛠️ How toUse  
### Installation & Setup  
1.Install dependencies using Poetry:  
```bash  
poetryinstall  
```  
2.Configure environment variables:  
   - Create a`.env`file referencing`.env.sample`  
   ```bash  
   # Example .env content  
   DATABASE_URL=sqlite:///db.sqlite3  
   ```

3.Seed the SQLite database:  
 ```bash
 python seed.py  
 ```

### CLI Usage  
1.Set OpenAIAPI key:  
  ```bash   
  exportOPENAI_APIKEY="your_openai_api_key"  
  ```

2.Run the resume generator:  
    ```bash    
    python generate_resume. py --resumeyour_base_resume_json.json --jdyour_job_description.txt  
    ```

---

## ⚙️ Citation  
No citationprovided  

--- 

Note: The repository appears to focus on practical application rather than academic research, so no citations or formal publications are referenced.