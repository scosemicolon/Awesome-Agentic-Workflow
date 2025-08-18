<!-- Original Repository Metadata
Repository: Level-Navi-Agent-Search
URL: https://github.com/chuanruihu/Level-Navi-Agent-Search
Stars: 81
Language: Python
Description: The Level-Navi Agent, a framework that requires no training and utilizes large language models for deep query understanding and precise search operations. The repo includes benchmarks, datasets, and tools for assessing LLM performance in web searches
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 04:23:56
-->

# Level Navi Agent Search (0 stars)

## 💡 Repository Summary
The Level-Navigating Agent Search repository provides an open source framework for building web search agents. It includes a benchmark dataset called Web22 Dataset and supports deployment of both open and closed-source models.

## 🔖 Repository Link  
https:// github.com/chuangruihua/LevelNaviAgentSearch

### 🧾 Repository Details
- **Stars:** 0  
- **Primary Language:** Not specified  
- *Topics:* None  

## 🎯 Category  
**Primary category**: Single Agent  
- Systems centered around a singular autonomous agent performing specific tasks like web search  
- Includes support for multiple models through flexible deployment options  

## ✍️ Description  
Level-Navigation Agent is a general-purpose framework for creating web search-based agents. The system enables complex queries to be broken down and processed iteratively across the internet to arrive at answers. It features a comprehensive dataset called the Web23 Dataset, which contains 461 samples spanning five domains: Finance, Gaming, Sports, Movies, and Events. The dataset is categorized into four types of questions: Simple, Conditional, Comparative, and Multi-Hop. 

The framework also includes visualization components such as:
- A diagram showing the overall structure of the agent.
- A breakdown of the composition of the Web Dataset.

## 📘 Paper Source  
- Research paper: [*Level Navi-Agent: A Benchamrk and Framework For Chinese Web Serch Agents*] (https:// chinaxiv. org/user/view. htm?uuid = 6cff 6 3a 4 - fdbd - 4ec 4- 95 01 - 8d 1d 6b 8c 82 72 & filetype = pdf)

## ⚙️ Method / Approach  
The Level Navigating Search Agent uses a modular design allowing for deployment of any model, whether open or proprietary. Its core functionality involves:
- Breaking down complex queries into manageable subtasks
- Iteratively retrieving relevant information from the web using APIs
- Evaluating retrieved data against criteria such as relevance, similarity, and coherence
- Providing final answers based on accumulated information

The system is evaluated using metrics including:
- Final Score ($S_{\text{final}}$)
- Coherence Score ($ S_{\mathrm{co}} $)
- Relevance Score ($ \mathrm{S}_{\mathrm{\text{rele}}} $)
  
The evaluation covers different model sizes and configurations, including zero-shot and three-shot learning setups.

## ✅ How to use  
### Installation Steps
1. **Clone the Repository**
   ```bash
   git clone https:/ /github.com/ chuan rui hu /Level - Navi - Agent - Search .git
   ```

2. **Set up Virtual Environment**
   Using Conda:
   ``` bash
   conda create -- name ai_search pytho n=3 .11 
   ```
   
3. **Install Dependencies**
   Enter the project folder and run:
   ```
   pip install - r requirements. txt
   ```
   
4. **Configure Search Engine**
   Obtain a Bing API key and set it in config/.env (`BING API`)

5. **Deployment Options**
   - **API Mode**: Get an OpenAPI key and configure in config.env (`API KEY`, ` MODEL NAME`)
   - Local Mode: Deploy via VLLM in server-mode

## ⛔ Citation  
No citation information was explicitly provided in the documentation. Users should refer to the accompanying paper for proper attribution.