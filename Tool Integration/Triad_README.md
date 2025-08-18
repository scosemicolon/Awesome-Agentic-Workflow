<!-- Original Repository Metadata
Repository: Triad
URL: https://github.com/ZJU-DCDLab/Triad
Stars: 11
Language: Python
Description: Repository for Paper Triad: A Framework Leveraging a Multi-Role LLM-based Agent to Solve Knowledge Base Question Answering
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-01 20:51:57
-->

# Triag: AFramework Leveraginga Multi- Role LLM-Based Agent to SolvKnowledge Base Question Answe (0⭐)

## 🌐 Repository Link  
https:// github.com/Z JU- DCDLab/Triad  

## 🧩 Category  
**PrimaryCategory: ToolIntegration**  
- Projects integrating with externaltools, APIs or third-partyservices  

## ✍️ Description  
Triad is a framework that leverages a multi-role large language model (LLM)-based agent to solve knowledge base question answering tasks. It integrates with external systems such as Virtuosto manage the knowledgebase and Elasticsearch (ES) to index entities and relations. The framework includes a pipeline for configuring and evaluating the system, along with detailed setup instructions. An accompanying diagram illustrates the overall framework structure.  

## 💡 Paper Source  
- [EMNLP’24 Paper](https:/ / aclanthology. org/2 02 4. emnlp-m ain. 10 1)  
- ArXiv preprint: [arX iv.org/ abs/2302 .14 32 1](https :// arxiv. org / abs / 24 0 2.  14420)  

## 🔧 Method/ Approach  
The framework employs a multi-agent system where different roles within the LLM collaborate to answer complex questions over a knowledge base (KB). This involves:  
1. **Knowledge Base Management**: Using Virtuosity to store and query data.  
2. **Entity Indexing**: Utilizing Elasticsearch to index entity relationships for faster retrieval.  
3. **Configuration & Evaluation**: Configuring the system via YAML files and running evaluation scripts to assess performance.  
4. **LLM Integration**: Incorporating OpenAI's API for generating responses through the multi-role agents.  

The system is designed to handle tasks like KBQA by combining reasoning capabilities of LLMs with efficient querying mechanisms.  

### 📎 Visual Elements  
- A diagram (`framework.png`) illustrating the system architecture and workflow.  

---

## 🛠️ How toUse  
### 🧰 Prerequisites  
- Deploy a Knowledge Base (e.g., Virtuosis v07 .20 .3297).  
- Set up Elasticsearch (v7. 5. 2) for entity indexing.  
- Export entities as TTL files into the `kb/ <kb-name> /<kb-version> /labels.t tl` directory.  

#### 📦 Installation  
Install dependencies using pip:  
```bash
pip instal l -r requiremen ts.txt
```  

#### 🔑 Configuration  
1.Enter your OpenAPI key in the file `open ai.key`.  
2.Create a configuration file in the `/conf` directory (e. g., `lc- quad-1 .0.conf`).  

#### ✅ Execution  
Run the evaluator script with the desired configuration:  
```
python -m evaluat or --config_ path '<your-config-n ame>'
```  
Example:  
`python - m evaluator -- config_ path 'lc - quad- 1. 0.conf'`  

Results will be saved in the folder `./resul ts`.  

---

### 📘 Citation  
```bibtex
@inproc eedings{ zong- etal-2  014-tri ad,
    titl e = "Tria d: A Framewor k Leverage ing a Mult i-Ro le LL M-based Ag ent to Sol ve Knowledg e Base Qu estion Ans wering",
    autho r = "Zhong, Ch ang and Yan , Yuc hen and Lu , Wei ming and Sh ao, Jian an d Huang, Yon gfen g and Chang , Heng an d Zhuang , Yu eting",
     bookt itle = "Pro ceedin gs of the20  2  Confer ence on Em pirical Meth ods in N atural Lan guage Pro cessing",
      year =  "2 2"
}
```