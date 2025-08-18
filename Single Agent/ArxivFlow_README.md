<!-- Original Repository Metadata
Repository: ArxivFlow
URL: https://github.com/tigerlcl/ArxivFlow
Stars: 46
Language: nan
Description: Agentic Workflow - Daily Track on Arxiv.org Paper
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 07:40:59
-->

# ArrixFlow (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/tigerslcl/ArxivFlow  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
AworkflowforautomaticallytrackingdailyupdatesonArxiv.orgpapers,preprocessingpaperinformationusinga seriesofmodules, andpostingthe results to aFeishugroupchatforreading. Designedforuseineducationandresearchcommunities. Includesdiagramsandimagesillustratingworkflowsetupandscheduledexecution.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
Theprojectusesa combinationoftoolsandapis to automate theprocessof fetching,parsing, and summarizingnewpapersfromArxiv. Keycomponentsinclude:  
- **JinaAPI**: Used as awebcrawlertofetchpapersfrom Arxiv.  
- DeepSeekLLM: Utilized for preprocessing and summarization of papercontent.  
-The workflowis built usingDify'sworkflowstudio, allowing forbothmanual and scheduled execution.  
-FinalresultsarepostedtogroupchatsviaFeishusbotwebhook.  

The system is designed to operate in a modular fashion, where each step (e.g., crawling, processing, summarizing, posting) is handled by separate components that can be configured independently.  

Key configuration parameters include keywords for filtering papers, maximum number ofpapers to process, andenvironmentvariables for API keys and webhooks.  

### 📌 Key Technical Elements  
- Uses **DSL (Domain Specific Language)** files for defining workflows (`ArxivDaily.yml`).  
- Integrates with **GitHub Actions** for scheduled execution (advanced mode).  
- Relies on **Feishubotwebhooks** for communication.  

---

## 🛠️ How toUse  
### Prerequisites  
- A **Dify** account (free plan available).  
  - [Difiy Website](https:/ /dify ai/docs/workfl ow/overview)  
- An **LLM provider API** (e. g., DeepSeek).  
   - [Deep Seek API](htts://platform deepseek com/api_keys)  
  [Jin a API](h ttps://j ina ai/) (1 M free credits fornewusers)  
-A **Fei shu GroupBot webhook** for sending messages.  

#### Steps to Build Your Own Workflow  
1. Log into your **Difi y Cloud** account and navigate to the **Studio** tab.  
2. Import the workflow definition file: `[dsl/ ArxivDaily yml]`.  
3. Set up environment variables:  
   ```bash
   FEISHU_DEV=your_feishu_webhook_url
   JINA=your_jina_api_key
   KEYWORDS="machine learning, NLP, computer vision"
   PAPER_NUM MAX=5
   ```
4. Execute the workflow:  
    - **Manual Mode:** Click "Run".  
    -- **Scheduled Mode:** Use [GithubActions](https: //github.com leochen-g dify-schedule).  

#### Example Output  
![FeishuDemo](image/ feishu demo png)  

---

### 📘 Citation  
No citationprovided  

--- 

## 🎯 Summary  
`Arxiv Flow` is a lightweight, modular workflow system for automating the retrieval, processing and sharing of new research papers from Arxiv, tailored for educational and research communities. It leverages tools like Dify, Jina, and DeepSeek to provide a seamless end-to-end solution for staying updated with the latest academic publications.