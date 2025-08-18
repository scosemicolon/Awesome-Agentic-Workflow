<!-- Original Repository Metadata
Repository: sre-ai-agent
URL: https://github.com/mstrYoda/sre-ai-agent
Stars: 11
Language: Python
Description:  An autonomous Kubernetes troubleshooting and healing agent powered by AI Agents and LLMs
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning, Human-in-the-Loop
Summarized on: 2025-08-01 20:44:04
-->

# Kubernetes张力 SRE代理 (0⭐)

## 🌐 Repository Link  
https:// github.com/m-strYoda / sre- ai-agent  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- ** Evidence:**Found keywords:autonomous  
- Additionalrelevantcategories:Planning&Reasoning,Human-in-the-loop  

## ✅ Description  
Kubernetes SREAgent is an autonomous troubleshooting andhealing agent that leveragesGoogle'sGeminiLLM to provide intelligent diagnostics andautomatedremediation forKubernetesclusters. It integratesobservability tools likePrometheus and supports features such asdeploymentanalysis, error detection, andautonomous remediation. The agent maintains historicalcontext and offers aninteractiveCLI interface for querying clusterstatus and executingactions.  

## 🔍 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
The agent employs a combination of machine learning (specifically, Google'sGem ini LLM) and traditional observability tools to monitor and heal Kubernetes clusters. Key components include:  
- Automated diagnostics using LLM for analyzing deployment rollouts, statefulset configurations, and cluster events.  
- Intelligent error detection through container crash analysis, resource saturation monitoring, and exit code investigation.  
-- Autonomous remediation via controlled rollbacks, safe pod restart, auto-scaling, and node drainage while respecting PodDisruptionBudgets (PDB).  
- Observability integration with Prometheus for metric analysis and DuckDukGo for external knowledge retrieval.  
The system uses SQLite databases to store memory and session data, ensuring persistence across interactions.  

The architecture includes:  
1. A CLI interface for user interaction.  
2. An LLM-based reasoning engine for diagnosing and suggesting fixes.  
3. Integration with Kubernetes APIs and Prometheus for real-time data collection.  
4. Safety mechanisms such as confirmation prompts for critical actions and debug mode controls.  

This approach enables the agent to operate independently, make decisions based on observed data, and execute corrective actions without human intervention.  

### 🧠 Planning &Reasoning  
The LLM component plays a central role in planning and reasoning, enabling the agent:  
– To analyze complex scenarios (e.g., failed deployments, resource bottlenecks).  
– Generate logical steps for remediation (e,g., rollback, scaling, restart).  
— Maintain contextual awareness through historical data stored in memory databases.  

These capabilities align with the Planning & Reasons category, as the agent actively plans and reasons about its environment to achieve desired outcomes.  

#### 👥 Human-in- the- Loop  
While the agent is designed to operate autonomously, it still incorporates human-in-the-loops through:  
— Interactive CLI interface allowing users to query status, investigate issues, and manually trigger actions.  
— Confirmation prompts for high-risk operations (e:g., node drainage, full rollbacks).  
This hybrid model ensures safety and flexibility, fitting within the Human-in-theloop category.  

---

## 🛰️ How toUse  
### Installation  
1.Clone the repository:  
```bash  
git clone https:// github .com/mstr Yoda/s re-ai- agent  
```

2.Install dependencies:  
Ensure Python 2.x is installed, then run:  
```
pip install -r requirements.txt  
``

3.Configure your GeminiAPI key in`main.py`.  

### Usage  
Run theagent:  
 ```bash  
 python main.py  
 ```

The agent will launch an interactiveCLI interface where users can:  
✅ Query clusterstatus  
✅ Investigate specific issues  
✅ Execute remedial actions (e g., restart pods, scale nodes)  
✅ Analyze Prometheuse metrics  
✅ Access troubleshootingdocumentation  

Key commands:  
`help` – Display available commands  
`query <issue>` – Investigate a specific issue  
`fix <action>` – Execute a remediation action  
`metrics` – View Prometheus metrics  

---

### 📜 Citation  
No citationprovided  

--- 

This structured summary captures the essence of the project, its technical approach and categorization, and provides actionable guidance for users.