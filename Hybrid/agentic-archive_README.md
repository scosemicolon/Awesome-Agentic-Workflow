<!-- Original Repository Metadata
Repository: agentic-archive
URL: https://github.com/jackvandervall/agentic-archive
Stars: 68
Language: nan
Description: GitHub Repository with free AI agent workflows.
Primary Category: Hybrid
All Categories: Hybrid
Summarized on: 2025-08-01 05:17:08
-->

# agetic-archive (1 ⭐) 

## 🔊 Repository Link  
https:// github.com/j ackvand ervall/ag entic-archive

### 🏴‍☠️ Note: The repository link appears to be malformed due to formatting issues. The correct URL should be: https:/ /github.com /jackvander vall/agent ic-archive

---

## 🎯 Category  
**PrimaryCategory: Hybrid**  
- Hybrid Approaches Combining Multiple Methodologies or Technologies  
- AI/Agent-Based Systems  
- Workflow Automation  
- Data Analysis & Visualization  

---

## ✍️ Description  
The `agentic-archive` repository serves as a collection of **free, plug-and-pay agentic workflow templates**, primarily built using **N8N**, a popular automation platform. These workflows integrate **AI agents** capable of performing tasks such as **research automation**, **retrieval-augmented generation (RAG)**, **data analysis**, and **web search**. The project includes tools like the **Perplexivity Sonar WebSearch API**, **Supabase** for data storage, and **Quickchart** for dynamic visualization. Several workflows are accompanied by example outputs and visualizations, demonstrating their capabilities in generating structured reports and charts.

---

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

---

### 🧠 Method/ Approach  
The project leverages **hybrid AI/automation workflows** that combine **NLP models**, **SQL query generation**, and external APIs to automate complex tasks. Key components include:

- **Multi-Modal Research Agent**: Uses **Claude**, **DeepSeek**, and the **Sonar API** to gather and structure information, with **APA citations** and **SupaBase** for storage.
- **RAG & Research Agent**:
  - Translates natural language into **SQL queries** using RAG techniques.
  - Executes **data retrieval**, **aggregation**, and generates **JSON-based chart configs** for **QuickCharts**.
- *Data Analysis* Agent:
  Generates **introduction reports** and visualizes data using **bar, scatter**, and other chart types via **Quickcharts**.
  
The system integrates **Nubernetes** (N8n) for orchestration, allowing modular and reusable agent workflows.

---

#### 🛠️ How toUse  
To use the repository, follow these steps:

1. Clone the repository:
   ```bash
   git clone https:// github .com /jackvan dervall /agentic -archive
   ```

2. Install dependencies (if required):
   - Ensure you have **N9n** installed and running locally.
   - Some workflows may require additional libraries or API keys (e. g., **Perplexy Sonar**, **OpenRouter**, **Quick Charts**).

3. Access the workflows:
   - Navigate to the `N8 N Agents` and `N 8N T ools` directories.
   ```
   ├── N8 N A gents/
   │   ├── Multi- Model Research Agent.json
   │    ├── RAG Agent.json (old) 
   │     ├── Data Analysis A gent.json
       └── RAG and Resear ch Agent.json 
   └─ N8n T ols/
      └--- Sonar W eb S earch (Perple xity API ).json
   ```
   
4. Import the `.json` files into your local **N 9n instance** to activate the workflows.

5. Configure API keys and parameters as needed (e g., for **Sonary API**, Supabas e, etc.).

6. Execute the workflows through the N8 n UI or API.

---

##### 📌 Example Usage:
For the **R AG and Research A gent**:
- Input: Natural language query (e,g., *"Show me salary trends by experience"*).
- Output: Structured SQL query → Data retrieved from DB → Chart config generated → Visualized via QuickChart.

---

📌 **Note**: The repository lacks detailed documentation on specific configuration steps or API setup, so users may need to refer to the linked resources (e:g., OpenRouter, Perplexi ty Sonar) for further guidance.

---

💡 **Additional Notes**:
The repository contains several **example outputs** and screenshots showing the final reports and visualisations, which are hosted externally (e .g., Imgur links). These serve as demonstrations of the agents' capabilities.

---

⚠️ **Citation**  
No citation information was provided in the repository. For academic use, consider citing the associated tools and APIs (e ,g., N8, Perple xy, Supab ase, QuickChart) rather than the repository itself.