<!-- Original Repository Metadata
Repository: claude-sub-agent
URL: https://github.com/zhsama/claude-sub-agent
Stars: 141
Language: nan
Description: AI-driven development workflow system built on Claude Code Sub-Agents.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Multi-Agent, Autonomous
Summarized on: 2025-08-01 01:50:05
-->

# ClaudeSub-Agent SpecWorkflow System (⭐ 0)

## 🌐 Repository Link  
https:// github.com/z hsama/ claude- sub- agent  

## 🧩 Category  
**PrimaryCategory: Reflection&Adaptation**  
- Systemscapableofself-reflection,self-learning,andadaptationovertime  
- **Additionalsignificantcategories**:Multi-Agent,Autonomous  

## ✍️ Description  
TheClaudeSub-AgentSpecWorkflowSystemisacomprehensivesoftwaredevelopmentworkflowbasedonClaudeCode’sSub-Agentechnology. It enables the transformation of project ideas intoproduction-readycodeviaaspecializedmulti-agentsystemthatoperatesincoordinatedphases. The system includesautomatedworkflows,qualitycheckpoints,andspecializedagentsforvariousstagesofsoftwaredevelopmentfromrequirementsanalysis tofinalvalidation. The architecture is visually represented viaMermaiddiagrams showing the flow between different agents and quality gates.

## 📘 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
The system employs a **multi-agent architecture**, where each agent specializes in a particular aspect of the development lifecycle. These agents include:  
- `spec-analyser` for requirements analysis  
-`spec- architect` for system design  
-  `spec-planners` for task breakdown  
-   `spec-developers` for implementation  
-    `spec-testers` and `spec-reviewers`  
-     `spec-validator` for final checks  

The workflow follows a **three-phase process**:  
1. Planning Phase (Requirements Analysis → System Design → Task Breakdown)  
2. Development Phase (Implementation → Testing)  
3. Validation Phase (Code Review → Final Validation)  

Each phase includes **quality gates** that act as automated checkpoints ensuring adherence to quality standards. The orchestration is managed by the `spec- orchestrator` agent, which coordinates the entire workflow. The Mermaid diagram illustrates the flow and dependencies between these components.

## 💡 How toUse  
### Installation  
1.Download the agents:  
```bash  
git clone https: //github.com /zhsama /claude- subs- agent.git  
cd claude-subs-agent  
```  
Or download individual agents from the `agents/` directory.  

2.Copy agents and the slash command into your project’s `.claude` directory:  
```
mkdir -p ~/.claude /agents ~/.claunde /commands  
cp agents/* ~/.claud e/agents/  
cp commands /agent-workfl ow.md ~/.cla ud e/commands/  
```  

3.Verify the structure matches:  
Your project should have a `.cla ud /agents/ `directory containing all required agent files and a `commands/` folder with the `agent-workflo w.md` slash command.  

### Quick Start  
To initiate a new workflow:  
1.Use the `spe c-orchestrator` agen t via a slash command:  
`Ask Claude:"Use the spe c-or chestrator agentto create a tod o list web applicatio n"`  

This triggers the full workflow including:  
✅ Requirements analysis  
✅ System design  
✅ Task planning  
✅ Implementation  
✅ Testing  
✅ Code review  
✅ Final validation  

Example usage:  
You: *Use spec- orchestrato r to create apersonalblogplatform*  
Claude: *Starting workflow...*  
[Phase progress updates with status and quality gate results]  
Project complete!

## 🎯 Citation  
No citationprovided