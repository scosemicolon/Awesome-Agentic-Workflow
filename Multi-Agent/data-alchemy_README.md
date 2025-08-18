<!-- Original Repository Metadata
Repository: data-alchemy
URL: https://github.com/evanvolgas/data-alchemy
Stars: 6
Language: Python
Description: A multi-agent system that automatically engineers features from any CSV/Parquet file using specialized AI agents powered by PydanticAI.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Orchestrated
Summarized on: 2025-08-02 02:17:17
-->

# Dataalchemy: Multi-Agent Feature EngineeringSystem (0⭐)

## 🌐 Repository Link  
https:// github.com/ evan volgas / data-alchemy  

## 🧩 Category  
**PrimaryCategory: Multi-agent**  
- Multi-agentsystems with multipleAI entities workingtogether  
- ** Evidence:** Foundkeywords:multi-agent  
- Additionalrelevantcategories:Orchestrated,Autonomous  

## ✍️ Description  
DataAlchemy is a multi-agent feature engineering system designed to automatically generate features from CSV/ Parquet files using specializedAI agents. It employs a service-orientedarchitecture for maintainabilityand extensiblity. The system includes a diagram illustrating its architecture and agent pipeline, which highlights the interaction between different components such as DataService, Orchest rationSvc, OutputService, and DisplayService. The four specialized agents—Scout, Alchemist, Curator, and Validator—work sequentially to profile data, engineer features, select optimal features, and validate results.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
Dataalchemy uses a ** service-orientedarchitectur e** that decouples functionalities into distinct services for bettermaintainability and testability. The core mechanism involves four specialized **AI agents** operating in sequence:  

1. **ScoutAgent (DataProfiler)**: Analyzes data structure, quality, and potential ML tasks. Outputs include data type detection, quality metrics, and domain insights.  
2. **AlchemistAgent (FeatureCreator)**: Generates new features through transformations like numeric operations, categorical encodings, and datetime features.  
3. **CuratorAgent (Selector)**: Selects the most relevant features basedon statistical significance and model performance.  
4. **ValidatorAgent**: Validates the final set of engineered features to ensure accuracy and consistency.  

The system supports both synchronous and asynchronous execution modes, allowing flexibility for small datasets or large-scale processing. It also provides tools for reporting, visualization, and recipe exporting.  

Key architectural benefits include:  
- Single-responsibility design for each service  
- Extensibility for adding new services  
- Testability and reusability across projects  

## ⚙️ How toUse  
### Installation & Setup  
No explicit installation instructions are provided in the README, but the package appears to be usable via pip or direct import. Ensure Python is installed and dependencies are met.  

### Basic Usage  
```python  
from dataalchemy import rundataalchemy  

results = rundataalchemy(  
    filepath="data.c sv",  
    targetcolumn="target" ,  # optional for supervisedlearning  
    outputpath="features.p arquet",  
     performance mode="medium")  # options: fast,medium,thorough  

print(f "Created { len(results[' selection'].selectedfeatures)} features")  
```  

### AdvancedUsage (Async)  
``` python  
fromdataalchemy import Dataalchemy, Performance Mode  
import asyncio  

async defadvancedexample():  
    alchem y = Dataalchemy(performancemode=Performance Mode.THOROUG H)  
    results=await alchemy.transfor m_data(  
        filepath="large dataset.parquet",   
        targetcolumn= "target",  
        outputpath= "engineeredfeatures.parque t",  
         samplesize=5 00 0  # for testing onsubset  
        evaluationoutput="evalu ationreport.json"  
    )  
    summary=alchemy.getpipeline summary(results)  
return results,summary  

results,summary=asyncio.run(advanc edexample())  
```  
This allows for more control over the pipeline, including sampling and generating evaluation reports.  

For full functionality, refer to the `DataAlchemy` class documentation and the agent-specific methods.  

---

## 📘 Citation  
No citationprovided