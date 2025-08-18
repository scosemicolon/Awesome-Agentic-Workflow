<!-- Original Repository Metadata
Repository: nexus-studio
URL: https://github.com/ttback/nexus-studio
Stars: 5
Language: JavaScript
Description: POC for agent workflow with tensorrt-llm
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 04:21:28
-->

# NexusStudio (AutoGEN + TensorRt-LLm) (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/ttbac/nexus studio  

## 🧩 Category  
**Primary category: Multi-Agent System**  
- Systems involving multiple interacting agents or AI entities working collaboratively  
- Integration of different AI models and tools within a unified framework  

## ✍️ Description  
NexusStudio is a Dev Contest project leveraging AutoGen and TensorRT-Llm to enable flexible AI workflows. It integrates local large language models (LLMs) with external APIs, tools, and desktop applications like Omniverse. The system supports both single-agent and multi-agent configurations, allowing agents to utilize various skills such as RAG, image generation, and interaction with NVIDIA platforms. The architecture emphasizes modularity, enabling deployment of TensorRT LLm as a primary model, tool, or part of a larger group of assistants.  

## 💡 Paper Source  
No paper sources or academic references mentioned.  

### 🧠 Method / Approach  
NexuStudio utilizes **AutoGen**, a framework for building conversational agents, combined with **TensorRT-LLL**, a library optimized for deploying large language model inference on NVIDIA GPUs. Key components include:  

- **Skill-based Architecture**: Customizable skills (Python functions) define how agents perform tasks, such as launching Omniverse, querying events with RAGE, or generating images via NVIDIA APIs.  
- **Multi-Agent Workflows**: Supports simple two-agent setups (user proxy + assistant) and complex group chats with multiple agents collaborating on tasks.  
-. **Integration with External Tools**: Leverages NVIDIA APIs, Omniverse for 3D simulation, and local Llm through TensorRT LLM.  
-- **RAG Pipeline**: Uses FAISS for efficient retrieval of relevant documents, enhancing query accuracy.  
--- **Modular Deployment**: TensorRT LLC can act as a standalone model, skill, or support agent in a multi-agent system.  

The system provides a web interface for managing sessions, adding skills, and configuring agent workflows.  

#### 🛠️ How to use  
To get started, follow these steps:  

1. **Clone the Repository**:  
   ```bash
   git clone git@gitHub.com: tt back/nexusstudio.git
   cd nexusstudio
   ```

2. **Install Dependencies**:  
    ```bash 
    pip install - r requirements.txt 
    ```
    If additional dependencies are needed, install corresponding requirement files like `requirements_a2F.txt`.

3. **Set Up Environment Variables**:  
     Configure environment variables in `autogentudio/env.py`, including API keys if required for external services.

4. **Run the Application**:  
      ```bash  
      .\run.bat  
      ```
      Or use the command-line interface:  
      `autogensudio ui -- port 880`

5. **Access the Web Interface**:  
       Open your browser and navigate to ` http://localhost :8091/ ` to interact with NexusStudio.  

6. **Use Skills**:  
        Add custom skills via the UI or integrate existing ones like `launch_omniVerse`, `test_local_llm_on_tensorrt`, and `look_up_gtc_event_details_with_rag`.  

#### ✅ Citation  
No citation information provided.  

---  
**Note**: The suggested categorizations have been adjusted from "Single Agent" to "Multi-Agent System" based on the detailed description and architecture outlined in the README.