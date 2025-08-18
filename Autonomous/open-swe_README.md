<!-- Original Repository Metadata
Repository: open-swe
URL: https://github.com/langchain-ai/open-swe
Stars: 95
Language: TypeScript
Description: An async, fully autonomous coding agent.
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning, Human-in-the-Loop
Summarized on: 2025-08-01 03:29:55
-->

# Features  

## �ink Repository Link  
https:// github.com/lang-chain-ai /open-sw e  

## 🎯 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence**:Foundkeywords:planning  
- Additionalrelevantcategories:Autonomous,Humans-in-the-loop  

## ✍️ Description  
OpenSWEisaclosed-sourcecloud-basedcodingagentbuiltwithLangGraph.Itautonomouslyunderstandscodebases,plansolutions,andexecutescodechangesacrossentirerepositories—frominitialplanningtoopeningpullrequests.TheprojectincludesaUIformanagingtasksandintegrationwithGitHubforautomatedtaskexecutionviaissue-labels.  

## 💡 PaperSource  
No papersourcementioned  

## ⚙️ Method/ Approach  
Open S WE leverages LangGraph to enable autonomous reasoning and planning. The system includes:  
- A dedicated planning phase to analyze codebases  
- Support for human-in-the-loops through real-time messaging  
- Parallel execution capability via cloud sandbox environments  
- Integration with GitHub for automated task creation and PR generation  

The architecture combines natural language processing (NLP) with code generation capabilities to perform full-stack development tasks.  

### Key Components:  
1. **Planning Module**: Uses reasoning to break down tasks into executable steps  
2. **Execution Engine**: Runs code changes in isolated sandboxes  
3. **Human-in-the-Loo p Interface**: Allows real-time interaction during task execution  
4. **GitHub Integration**: Automatically creates issues and PRs  

## 👨‍🔧 How toUse  
### From the UI  
1 Visit [https:// swe.langchain .com](https ://swe .langchain.com)  
2 Create new tasks through the web interface  
3 Monitor progress and interact with the agent in real-time  

### From GitHub  
1 Add the label ` open-swe` to a GitHub issue to trigger the agent  
2 Use ` open -swe-auto ` for automatic plan acceptance  
3 For advanced tasks, add ` open- swe-max ` or ` open-sw e-max-auto ` to use Claude Op us 4  

### Local Development  
1 Follow the documentation at [https : //docs.lang chain.com/l abs/swe](https:/ /docs.langch ain.com/l ab s/swe)  
   - Install dependencies  
   ```bash
   npm install
   ```
2 Run the local server  
   ```
   npm start
   ```

## 📘 Citation  
No citationprovided  

---  
*Note: The repository appears to be actively developed but not yet suitable for production. Users should review the documentation and test thoroughly before deployment.*