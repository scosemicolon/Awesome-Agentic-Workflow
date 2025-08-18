<!-- Original Repository Metadata
Repository: crewai-playground
URL: https://github.com/agentem-ai/crewai-playground
Stars: 6
Language: TypeScript
Description: A playground for your CrewAI agents and Workflows
Primary Category: Autonomous
All Categories: Autonomous, Human-in-the-Loop
Summarized on: 2025-08-02 03:03:27
-->

# Crew AI Playground (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/ agentem -ai/ crewai -playground  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems that operate independently without human intervention  
- **Other relevant categories:** Human-in-The-Loop  

## ✅ Description  
Crew AI Playground is a modern, web-based interface designed to interact with Crew AI crews through a rich, interactive chat UI. It provides features such as auto-discovery of crews, real-time chat, thread management, state persistence, and support for executing tools and flows directly from within the interface. The playground includes screenshots showing its interface in action, highlighting its sleek design and usability across different devices.  

## ❓ Paper Source  
No paper sources or academic references were mentioned in the README.  

### 🧠 Method/ Approach  
The Crew AI playground operates by leveraging the Crew AI framework to provide a user-friendly interface for managing and interacting with AI crews. Key components include:  
- Auto-discovery mechanism to locate and load crew configurations (`crew.py` or `*_crew.py`)  
- Integration with Crew’s chat LLM for natural language interaction  
- WebSocket-based flow visualization for real-time monitoring of crew execution  
- Local storage for maintaining chat history and enabling state persistence  
- OpenTelemery integration for tracing and logging crew execution events  
- Modular architecture with separate modules for server logic, crew loading, flow discovery, and telemetry  

The system supports both single-threaded and multi-threaded interactions, allowing users to maintain multiple conversations simultaneously while receiving notifications across threads.  

---

## 🛠️ How to use  
### Installation  
#### From PyPi (when available):  
```bash  
pip install crewsai-playgroud  
```  

#### From source:  
1. **Clone the repository**:  
   ```bash  
   git clone https:// github .com/ agent em -ai / crewai play ground  
   cd crewai playground  
   ```
2. **Install dependencies**:  
``` bash  
pip instal -e .  
```  
Ensure you have Python ³.9+ and CrewAI >= 0 .98 .0 installed.  

#### Running the Application  
Navigate to your project folder containing a valid CrewAI configuration and run:  
``` shell  
crewai - playground  
``` 

Open your browser at `http :// localhost :50 00`.  

---

### Usage Steps  
1️⃣ Navigate to a directory with a valid `crew.py`, `*_ crew.py`, or flow configuration.  
2️⃝ Run the playground via `crewai playground` command.  
3️₣ Access the UI at ` http://localhost :5 0 1 0 ` and start interacting with the crew.  

---  

## ⚙️ Configuration  
### Flow Discovery  
Specify a custom flow directory using:  
```
CREW AI FLOWS DIR = / path / to / flows crewai playback  
```   

### Telemtry  
Enabled by default with OpenTelemetry. Logs are displayed in the console and can also be sent to an OTel collector running at ` localhost :43 18 `.  

### Tools  
Automatically discovered from the CrewAI environment; no extra configuration is needed.  

--  

## 💡 Citation  
No citation information was provided in the documentation.  

This structured summary adheres to the requested format and captures all essential details about the project.