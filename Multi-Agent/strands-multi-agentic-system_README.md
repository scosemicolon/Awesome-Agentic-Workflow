<!-- Original Repository Metadata
Repository: strands-multi-agentic-system
URL: https://github.com/madhurprash/strands-multi-agentic-system
Stars: 5
Language: Jupyter Notebook
Description: This repository contains samples on Strands SDK, a model driven approach to building Agentic AI systems in just a few lines of code, easily. 
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 05:29:15
-->

# Build A Meta-Tool Calling Multi-Agentic System Using StrandsSDK (0⭐)

## 🌐 Repository Link  
https:// github.com/madhu rprash /strands -multi -agentic -system  

## 🧩 Category  
**PrimaryCategory: Multi -Agent**  
- Multi -agent systems withmultiple AI entitiesworkingtogether  
- ** Evidence:** Foundkeywords: multi -agent, agentic system, agents -as -tools, meta -tooling, human -in -the -loop  

## ✍️ Description  
This repository provides a comprehensive example of a sophisticated **Multi-Agent Collaboration** (MAC)** system designed specifically for **hedge fund analysis** using the **Strands AgentsSDK**. It showcases a **hierarchical architecture** where specialized financial analysts act as tools within a larger coordination framework. The project includes an **architecture diagram** illustrating the use of the **agent-as -tools** pattern, along with features like **observability**, **traces**, and **logging**. The implementation leverages **Claude4Sonnet** and other models via **AWSBedrock** for various analytical tasks.  

## 🔍 Paper Source  
No paper sources or academic references were mentioned in the README.  

### 🧠 Method/ Approach  
The system employs a **multi -agent architecture** with a **lead analyst agent** acting as a **meta -coordinator** that dynamically selects and orchestrates **specialized sub -agents** for specific financial analyses. These sub -agencies include:  
- Fundamental Analyst Agent (**Claude3Haiku**) for financial statement review  
- Technical Analyst Agent(**AmazonNovaLite**) for stock price and technical indicator analysis  
- Market Analyst Agent(Claude3 Haikus) for market sentiment and options data  

The system supports **multi-model integration**, allowing different models to be assigned to specific agents based on their strengths. It also includes **custom tools** for retrieving financial data, executing code safely, and managing memory and logs. Additionally, it incorporates **human -in-the -loop workflows** for sensitive actions requiring manual approval.  

Key components include:  

- **Custom Tools**: For fetching financial data (e.g., income statements, stock prices, options chains).  
- Code Generation & Execution: Utilizing **LiteLLM** with **AWS Bedrock** to generate and execute Python code securely.  
- Pre -built Utility Tools: Such as `calculator`, `file read`, `memO_memory`, `python repl`, `current time`, and `journal`.  
- Observability & Logging: Detailed tracing and logging for debugging and monitoring.  

The overall structure enables **dynamic tool selection**, **modular analysis**, and a **scalable framework** for complex financial decision-making processes.  

---

## 🛠️ How To Use  
To set up and run this multi -agential system, follow these steps:  

1. Clone the repository:  
   ```bash
   git clone https:// github .com /madhur prash / strans -multi-agentic - system
   ```

2. Install dependencies:  
Ensure you have the necessary libraries installed, including those related to **Strand s SDK**, **AWS Bedsrock**, and any other required packages. You may need to install additional tools such as **Lite LLM** and **Python** environments.  

3. Configure Models:  
Set up the models being used (e. g., **Claud e4Son net**, **Cla ude3 Ha iku**, **AmazonNova Lite**) according to the documentation provided by **Stran ds Agents SDK**. Ensure API keys and credentials are properly configured.  

4. Run the System:  
Execute the main script or interact with the agents through the defined interfaces. Example command:  
```bash
python main.py
```

5. Interact with Agents:  
Use the provided tools and functions to query financial data or request analysis from the agents. For instance:  
```
run_analysis("fundamental", "AAPL")
```

6. Monitor and Log:  
Check the logs and traces generated during execution to monitor agent interactions and ensure proper functioning.  

Note: Specific setup details depend on the **actual implementation** and configuration files included in the repository.  

---  

## 💡 Citation  
No citation information was provided in theREADME.  

Let me know if you'd like help setting up or running this system!