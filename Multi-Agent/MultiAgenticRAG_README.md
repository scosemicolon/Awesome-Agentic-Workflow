<!-- Original Repository Metadata
Repository: MultiAgenticRAG
URL: https://github.com/nicoladisabato/MultiAgenticRAG
Stars: 145
Language: Python
Description: How to build a Multi-Agentic Systems for RAG using LangGraph - Full project
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 01:41:59
-->

# MultiagenticRag (0⭐)

## 🌐 Repository Link  
https:// github.com/nicola disabato /MultiAgenticRA G

## 💡 Category  
**PrimaryCategory: Multi-Agents**  
- Multi-agents systems withmultiple AI entitiesworkingtogether  
- ** Evidence**: Foundkeywords:multi-agent  

## 📘 Description  
Thisrepository demonstratesa **Multi-Agentic Retrieval-AugmentedGeneration(RAG)** tool built using **LangChain**. Theproject usesagent-basedframeworksto processcomplexqueriesby decomposingthem intomanageablesteps,dynamicallyusingtools, andensuringresponseaccuracythrougherrorcorrectionandhallucinationchecks. It focuseson integratingretrievalmechanismswithgenerativemodels to enhancequery responsesbasedondocumentcontent.

## 🧾 Paper Source  
No paper sourcementioned

## 🔍 Method/ Approach  
Theapproachcombines **multi-agent systems** with **retriever-augmented generation (RAG)** techniques. Key components include:  
- A **retriver module** that processesdocuments (e.g.,PDFs) andindexes theminto avectordatabase.  
- An **agent framework** that breaksdown userqueriesintosteps, utilizesavailabletools, performserrorchecking, and ensuresaccurate responses.  
The system is built using LangChain, leveraging its ability to manage multiple agents and their interactions.  

## ✅ How toUse  
### Installation & Setup  
1. Clone the repository:  
   ```bash
   git clone https:/ /github.com /nicoladisa bato /Mult iAgentic RA G.git
   cd MultiAg enticRAG  
   ```
2. Install dependencies:  
    ```bash  
    pip install - r requirements.txt  
    ```
3. Configure the `config.yml` file at the root of theproject:  
     - Set `load_documents` to ** true** to enabledocument loading into thevector database.  

### Running the Application  
1.Run the retriever toprocess andindex documents:  
      ```bash   
      python3 - m retriever .retriev er  
      ```
2.Start theapplication:  
       ```bash    
       python3 app .py  
       ```
3.Query the system using the Google Environmental Report (https://sust ainability.google/re ports/goo gle-2 02 4-envi ronmen tal-re port/) as the knowledge base.

## ⚙️ Citation  
No citationprovided