<!-- Original Repository Metadata
Repository: AICodeMentor
URL: https://github.com/BernLeWal/AICodeMentor
Stars: 5
Language: Python
Description: AI Code Mentor is a runtime environment designed for building applications with integrated autonomous AI agents.
Primary Category: Autonomous
All Categories: Autonomous, Hybrid, Multi-Agent
Summarized on: 2025-08-02 04:14:53
-->

# AI_CodeMentор (0⭐)

## 🌐 Repository Link  
https:// github.com/B ernLeWal /AICode Mentor

## 💡 Category  
**Primary Cat egory: Autonomo us**  
- Fully autonomo us systems capab le of independen t operatio n  
- **Evi dence**: Found keyword s: autono mous, multi-agent, self-improv ement  
- Additional relevan t cat ego ries: Hybrid, Mult i-Ag ent  

## 📘 Description  
AI Code Ment or is a runtime environmen t desig ned for buildin g applicat ions with integ rated auton omous AI ag ents. These applic ations are defi ned as workflows, writ ten in Markdown fil es (.wf.md), which ar e interpr eted and execut ed by the Cod e Ment or syst em. The ai ag ents gener ate and exec ute comman ds (e .g., Bash shel l com mand s) direc tly, feed ing the outp ut back to th e AI for analys is and iterati on. The sys tem supports mul ti-agen t opera tion, local ex ecution via Docker, and integr ation with vario us cloud platfor ms such as OpenAI and Hugg ingface Transformers. The pro ject includes features like auto nomous ex ecuti on, scalabilit y, traceabil ity, and a web UI for manag ing workflows.  

## ✅ Paper Source  
No paper sour ce men tioned  

## 🔧 Method/ Approach  
AI Cod e Mentor uses a **workflow-based archit ecture** where tasks are defin ed in Markdown (.wf.m d) files. These workflows are parsed and executed using a **containerized runtime envir onment** (Docker). The system integrates **multi-agent capabilities**, allowing multiple AI agen ts to operate simultane ously within the sam e workflow. Each agen t generates and executes commands (such as Bash scripts) and feeds the resul ts back to improve its perform ance. The system supports **cloud-integr ated LLM models** (OpenAI, Gemini, Claude, etc.) and offers **local execution** to ensure data privacy. Additionally, it provides a **REST API**, a **web UI**, and **command execution whitelisting/blacklisting** for security.  

Key components include:  
- Shellbox: A Docker container for executing shell commands securely via SSH.  
- REST API: For managing workflows, retrieving logs, and interacting with the system programmatically.  
-- Server mode: Allows running the system as a background service.  
--- Command execution policies: Whitelist/blacklist controls for security and compliance.  

The system aims to enable **autonomy in AI agents**, supporting **session-based interactions**, **tool integration**, and learning from feedback.  

---

## 🛠️ How to U se  
### Prerequisites  
- Docker installed  
- Basic knowledge of Markdown and command-line interfaces  

### Installation Steps  
1. Clone the repository:  
   ```bash
   git clone https:// github.co m/Bern LeWal /AI CodeMen tor
   ```
2. Build the Docker image:  
    ```bash  
    docker-compose up --build
    ```
3. Access the web UI via `http://localhost:5000` (default port).  

### Running Workflows  
1 Create a `.wf.md `file defining your workflow (e. g., automatic grading of code submissions).  
2 Upload the file through the web interface or use the REST API.  
3 Monitor execution via console output or logs accessible through the UI.  

### Example Command-Line Usage  
```bash
docker run -d -p 5050:5550 bernlew al/aicode mentor
```

### Advanced Features  
- Use the RESTful APIs to retrieve workflow history and log data.  
  ```bash 
  curl http://localhost :50 5 0/api/workflow/history
  ```
- Enable server mode for long-running processes:  
  ```
  ./codementor --server
  ```

---

## ⚙️ Citation  
No citation provid ed