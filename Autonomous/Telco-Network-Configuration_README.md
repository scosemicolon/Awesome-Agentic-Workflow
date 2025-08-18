<!-- Original Repository Metadata
Repository: Telco-Network-Configuration
URL: https://github.com/bubbleran/Telco-Network-Configuration
Stars: 10
Language: Python
Description: The goal of this blueprint is to develop an agentic AI workflow that provides insight to the end user on close-to-optimal configuration values for specific RAN parameters at a cell-site.
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation, Orchestrated
Summarized on: 2025-08-01 21:38:42
-->

# Username：$oautHTOKEN (0⭐)

## 🌐 Repository Link  
https:// github.com/bubble ran/Tel co-Network -Configuration  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- **Additiona lrelevantcategories**: Reflection&Adaptation,Orchestrated  

## ✍️ Description  
Thisrepository presents an **AgenticAI blueprint** for autonomous telco network configuration andoptimization. Built on the Bubble RAN 4G/5G Open RAN platform, the system leverages real-time andhistorical data to dynamically tune RANparameters such as TX/RX gain, MCSselection, handovers, andpower control. The solution includes three key agents:  
- ConfigPlannerAgent: UsesLLM to suggest optimal configurations based on aggregated data.  
- ValidationAgent: Validates new configurations by comparing KPI metrics before retaining or reverting.  
 - MonitoringAgent: Continuously monitors network performance and adapts to changingconditions.  
The system supports autonomous decision-making, reflection through feedback loops, and orchestrated multi-layer adjustments across vendors. A video demo is included to illustrate the workflow.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
The project employs an **agent-based architecture** with three core components:  
1. **ConfigPlanner Agent**: Ingests network statistics and KPI data, then uses a large language model (LLM) to analyze and recommend parameter values.  
2. **ValidationAgent**: Applies proposed configurations and evaluates their impact on KPI performance using weighted averages. If performance degradates, it reverts the change.  
3. **MonitoringAgent**: Continuously observes network behavior and triggers adaptive responses.  

The system integrates with the **BubbleR AN 5 G O-R AN network platform**, enabling cross-layer orchestration and vendor-neutral operations. It relies on real-time telemetry and historical data for decision-making.  

Key techniques include:  
✔️ Real-time analytics and K PI evaluation  
✔ Adaptive configuration tuning via LLM inference  
✔ Feedback-driven reflection and adaptation  
✔ Multi-layer orchest ration for coordinated network management  

## ⚙️ How toUse  
### Step-by-step Setup  
1️⃣ **ObtainNVIDIA API Key**: Access NVIDIA NIM services for the LLM component.  
   - Visit [NVIDIA NIM](https://ngc.nvidia.com/) to register and retrieve credentials.  
   
2️⃝ **Setup the Blueprint Repository**: Clone the repo and configure environment variables.  
```bash
git clone https:// github .com /bubble ran /Tel co-N etwork -Configuration  
cd Telco-N etwor k-Configuration  
export NVIDIA_API_KEY=your_api_key_here  
```

3️₣ **Deploy the Application**: Follow the deployment guide in the `Quickstart Guide` section.  
Ensure you have access to the Bubble Ran 5g O-Ran platform and necessary hardware/software prerequisites.  

### Example Workflow  
After launching the UI:  
✅ Input current network stats and K PIs  
✅ Request configuration suggestions from the Config Planner Agent  
✅ Validate proposed settings using the Validation Agent  
▶️ Monitor performance and accept/reject changes based on K PI outcomes  

## ❓ Citation  
No citationprovided  

---  
*Note: The repository appears to be incomplete, with some sections cut off. For full functionality, ensure access to NVIDIA N IM and the Bubble Ra n 5 g O-R an platform.*