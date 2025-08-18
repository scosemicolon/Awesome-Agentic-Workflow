<!-- Original Repository Metadata
Repository: AutoCoA
URL: https://github.com/ADaM-BJTU/AutoCoA
Stars: 122
Language: Python
Description: AutoCoA (Automatic generation of Chain-of-Action) is an agent model framework that enhances the multi-turn tool usage capability of reasoning models. 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous, Tool Integration
Summarized on: 2025-08-01 02:21:21
-->

# AutoCOA (1 ⭐)  

## �ink Repository Link  
https:// github.com/ ADa M-BJT U/AutoCOA  

## 🎯 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence**:Foundkeywords:reasoning,chain-of-action,toolusage,multi-turnreasoning  
- Additionalrelevantcategories:Autonomous,ToolIntegration  

## ✍️ Description  
AutoCo A (AutomaticgenerationofChain-of-Actio n) isanagentmodelframeworkthatenhancesthemulti-turntoolusagecapabilityofreasoningmodels.TheframeworkinternalizestheChain-of-A ction(CoA)generatio n,allowingagentmodelstoautonomouslydecidewhenandhowtouseexternaltoolsimprove taskcompletioninopen-domainQAtasks,particularlythose requiringlong-ter mreasoningandmulti-stepactions.  

## 💡 PaperSource  
- [arX iv](https:// arxiv.org /abs/ 25 03 .06 58 0): [arXi v:2510.0 65 80 ](https://www.arxiv.org/pdf/2 50 3. 064 8 1.pdf )  
- PDF: [CoA_pap er.pdf](https ://github.com /ADa M -BJTU /AutoCOA /blob /main /CoA _paper.pdf )  

## ⚙️ Method/ Approach  
AutoCO A employs a framework that integrates **Chain-of -Action ( CoA ) generation** directly into reasoning models, enabling autonomous decision-making regarding tool usage. Key components include:  
- End-to-end tuning via **SupervisedFine-Tuning(SFT)** and **ReinforcementLearning(RL)** for smooth transitions between reasoning phases and action execution.  
- Step-level action triggering using **contrastivel earning** to teach the model optimal timing for taking actions during complex reasoning tasks.  
 - Trajectory-level optimization through **fullChain-ofThought(CoT)** and Co A sequences to enhance model behavior.  
  - An **internalworldmodel** simulates tool interactions dur ingtraining to reduce dependency on real-world environments.  

This approach enables agents to perform multi-step reasoning and execute actions efficiently without explicit human intervention.  

 ## 🧱 HowtoUse  
Currently, no detailed installation or usage instructions are provided in the README. However, the repository appears to contain:  
 - A paper describing the theoretical foundation of AutoCO A.  
   A potential implementation or codebase for the framework.  
To explore further, users would need to:  
1. Clone the repository:  
```bash
git clone https:// github .com /AD aM -BJ TU /Auto COA
```  
2. Review the paper and code structure to understand the implementation details.  
3. Experiment with the framework by modifying or extending the existing codebase.  

For advanced usage, additional documentation or community support may be required.  

### 📜 Citation  
No citation information or BibTeX entry is provided in this repository. Users interested in citing this work should refer to the accompanying paper or contact the authors directly.  

---  
*Note: This summary is based solely on the provided README content and public metadata. Further exploration of the repository may reveal additional details.*