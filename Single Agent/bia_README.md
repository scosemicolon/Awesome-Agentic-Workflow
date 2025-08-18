<!-- Original Repository Metadata
Repository: bia
URL: https://github.com/biagent-dev/bia
Stars: 36
Language: Python
Description: BioInformatics Agent (BIA): Unleashing the Power of Large Language Models to Reshape Bioinformatics Workflow
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 09:18:01
-->

# Bio Informatics Agent BIA: Unleash the Power Of LLMs To Reshape Biinformatics Workflow  (0 stars)

## 🌐 Repository Link  
https://.github.com/bioagent-dev/bia  

## 🧩 Category  
**Primary category: Single-Agent System**  
- Systems that operate around a singular autonomous agent capable of performing specific tasks independently  

## ✍️ Description  
BioInformaticsAgent (BIO) is a command-line tool that leverages large language models (LLMs) to streamline bioinformatics workflows. It provides functionalities such as searching biological datasets, extracting metadata, reading count matrices, and extracting pipelines from scientific papers. The tool is designed to integrate with various APIs like DashScope and OpenAI, enabling users to perform complex data analysis tasks using natural language prompts.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔧 Method/Architecture  
The BIA tool operates through a modular CLI interface that interacts with LLM-based services via API calls. Key features include:

- **Geo Search**: Querying biological databases (like GEO) using natural-language queries.
- **Metadata Extraction**: Parsing metadata from GEO samples using LLM-powered tools.
- *Count Matrix Reading*: Extracting gene expression data from files into formats compatible with downstream analysis.
- Pipeline Extraction: Using LLM capabilities to parse and summarize experimental workflows described in markdown-formatted scientific papers.

The architecture relies heavily on external APIs for model inference and integrates with standard bioinformatics file formats (e.g., `.h5ad`, `.soft.gz`).

## 🛠️ How to use  
### Installation  
Install the package directly from the source:  
```bash
pip instal -e .  
```

Before running, set up the required API keys:  
For DashScope:  
```
export DASHSOPE_APIKEY="your_apikey"  
```  
For OpenAI:  
 ```
 export OPENAI_APY_KEY="your_openai_key"  
 export OPENAPI_API_BASE="your_base_url"  
 ```

### Usage Examples  
1. **Search for Samples**:  
   ```bash
   biagent geo_searc "breascancer"  
   ```

2. **Extract Metadata**:  
    ```bash  
    biagent --mode qwen_max metadata --gsid GSM3876547  
    ```

3. **Process Multiple Samples**:   
    ``` bash  
    biagent --model qwemax metadata --sof_file_list soft_files.txt -p 2 -o metadata.csv -c cache_dir  
    ```
    
4. **Read Count Matrix**:  
     ```bash   
     biagent count_matrix -g GSM376657 -o count_matrix_h5ad  
     ```

5. **Pipeline Extraction**:  
      ```bash 
      biagent pipeline_extractor -p parsed_paper.md -o pipeline.html  
      ```

## 🖋️ Citation  
No citation information was provided in the repository. Users should refer to the official documentation or contact the maintainers for proper attribution.