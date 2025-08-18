<!-- Original Repository Metadata
Repository: open-assistant-api
URL: https://github.com/MLT-OSS/open-assistant-api
Stars: 347
Language: Python
Description: The Open Assistant API is a ready-to-use, open-source, self-hosted agent/gpts orchestration creation framework, supporting customized extensions for LLM, RAG, function call, and tools capabilities. It also supports seamless integration with the openai/langchain sdk.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Orchestrated, Tool Integration
Summarized on: 2025-07-31 23:21:00
-->

# OpenAssistant API (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/ MLT- OSS / open-assistant- api  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  

## 💡 Description  
OpenAssistantAPIis an open-sourceself-hostedAIintelligentassistantAPIcompatiblewiththeofficialOpenAIinterface. IthasfeatureslikeRAGengineintegration,supportforcustomfunctions,messagestreamingoutput,andsupportslocaldeployment. ItprovidesanalternativefordeveloperslookingtoimplementLLMapplicationswithoutrelyingonclosed-sourceplatforms.  

## ✍️ Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
The system provides an API interface that mimics the OpenAI API, allowing developers to integrate various large language models (LLMs) via third-party services like One API. It supports RAG (Retrieval-Augmented Generation) through integration with the R₂R engine, enabling document-based question answering. Key features include:  
- Compatibility with OpenAI's client libraries  
- Support for multiple file formats in RAG  
- Message streaming output  
- Local deployment capability  
- User authentication via bearer tokens  

## 👨‍💻 How toUse  
### Installation & Setup  
1. Ensure Docker and Compose are installed.  
2. Clone the repository:  
   ```bash  
   git clone https:// github .com / MLT - OSS /open - assistant -api  
   cd open - assistant-api  
   ```
3. Configure environment variables in `docker-composer.yml`:  
   - Set `OPENAI API KEY` for model access  
   Optional: Set `BING SUBSCRIPTION KEY` if using Bing search  
   For RAG:  
     ```bash
     FILE_SERVICE MODULE= app .services .file .impl .r2 r_file .R2 RFileService  
     R2 R BASE URL= http ://<r 2r api address>  
     ```
4. Run with docker-compose:  
    ```bash   
    docker compose up-d  
    ```

## 📘 Citation  
No citationprovided  

## ❗ Notes  
- The project includes a Chinese, Japanese, and English README for broader accessibility.  
- A permissions system is included for user isolation, configurable via `APP AUTH ENABLE`.  
- Example usage is provided in the `examples` directory, including a script to run an assistant.  
---