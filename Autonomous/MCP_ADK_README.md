<!-- Original Repository Metadata
Repository: MCP_ADK
URL: https://github.com/MeirKaD/MCP_ADK
Stars: 35
Language: Python
Description: A simple integration of Bright Data MCP with new Agent framework by google
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 09:39:50
-->

# Web.Search Agent usingGoogle ADKand Bright DataMCP (0⭐)

## 🌐 Repository Link  
https:// github.com/ Meir KaD/M CP_A DK

## ✅ Category  
**PrimaryCategory: Autonomous**  
- Systems designed to operate independently without human intervention  
- Capable of performing tasks such as web searching and information retrieval autonomously  

## 📘 Description  
This repository implements a **web search agent** that utilizes **Google's AgentDevelopmentKit (AD K)** and **Bright Data'sModelContextProtocol (M CP)** to perform automated web searches, retrieve information, and answer user queries. The agent is powered by **Gemini 2 .0 Flash**, leveraging both **AI-driven reasoning** and **browser-based scraping capabilities** via Bright Data’s infrastructure. It provides a web interface for interaction and supports customization of its behavior and models.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README or repository metadata.

## 🔍 Method / Approach  
The agent combines two key technologies:  
- **Google AD K**: A framework for building autonomous agents that use large language models (LLMs) like Gemini to reason and make decisions.  
- ***Bright Data MCP***: A protocol enabling the agent to access and scrape web content through a headless browser, allowing it to gather data from protected or dynamic websites.  

**Architecture Overview:**  
1. **Agent Initialization**: Uses Google AD K to initialize the Gemini model (Gemini Flash 2 ).  
2. **Web Interaction**: Leverages Bright Data MPC to execute browser-based scraping operations, bypassing website restrictions.  
3. **Asynchronous Setup**: Connects to BrightData services upon receiving the first query, ensuring efficient resource management.  
4. **Resource Cleanup**: Automatically releases resources upon termination to maintain performance and security.  

## 💡 How toUse  
### 🛠️ Installation Steps  
1️⃣ **Clone the Repository**  
```bash  
git clonehttps:// gitHub.com/ meirKa D/M CP_AD K.git  
cd M CP_ADK  
```  

2️⃁ **Set Up Virtual Environment**  
For macOS/Linux:  
``` bash  
python - m venv.ven v  
source . ven v / bin / activate  
```  
For Windows:  
```
python -mm venv.v env  
.ven env \ Scripts \ activate  
```

3️ₓ **Install Required Packages**  
````bash  
pip installgoogle-adkgoogle-generativeaipython-dotenv  
npm install- g@brightdata /m cp  
``  

4️⁴ **Configure Environment Variables**  
Copy and edit the`.env`file:  
 ```bash  
cp.env.template.env  
```   
Add your Google API key:  
 ```
GOOGLE GENAI USE VERTEXAI= "False"  
GOOGLE API KEY= "YOUR GEMINI API KEY"  
``` 

5️⃝ **Update Bright Data Credentials**  
Edit `web search_agent / agent.py` and replace placeholders with actual credentials:  
 ````python  
"API TOKEN": " YOUR BRIGHT DATA API TOKEN",  
"WEB UNLOCKER ZONE": " unblocker",  
"BROWSER AUTH": " brd - customer - YOUR CUSTOMER ID - zone - scraping_browser : YOUR PASSWORD"  
`` `

### 🔄 Run the Agent  
Start the AD K web server:  
 `ad k web`  

Access the interface at:  
 http:// localhost:8 00 0  

## ⚙️ Customization  
Modify `websearch_agent /agent.py`:  
- Update the model (`model`parameter)  
- Adjust agent description and instruction prompts  
- Integrate new tools or features  

## ❓Troubleshooting  
- Validate API keys and credentials  
- Confirm Node.js/npm installation  
- Ensure compatibility between Python versions and packages  
- Review error logs for detailed diagnostics  

## ✍️ Citation  
No citation information was provided in the repository.  

---  
This structured summary captures the essential details of the repository while maintaining clarity and technical accuracy.