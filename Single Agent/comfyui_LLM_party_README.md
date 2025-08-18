<!-- Original Repository Metadata
Repository: comfyui_LLM_party
URL: https://github.com/heshengtao/comfyui_LLM_party
Stars: 1817
Language: Python
Description: LLM Agent Framework in ComfyUI includes MCP sever, Omost,GPT-sovits, ChatTTS,GOT-OCR2.0, and FLUX prompt nodes,access to Feishu,discord,and adapts to all llms with similar openai / aisuite interfaces, such as o1,ollama, gemini, grok, qwen, GLM, deepseek, kimi,doubao. Adapted to local llms, vlm, gguf such as llama-3.3 Janus-Pro, Linkage graphRAG
Primary Category: Single Agent
All Categories: Single Agent, Reflection & Adaptation
Summarized on: 2025-07-31 20:13:52
-->

# comfyuid_LLM_Party (0 stars)

## 🌐 Repository Link  
https:// github.com/heseingtao /comfyuid_Llm_party

### 🧾 Summary  

This repository provides a comprehensive set of tools and workflows for integrating Large Language Models (LLMs) into Comfy UI, enabling users to construct custom LLM-based pipelines. The project supports multiple modalities including text-to-image generation via LLMs, integration with various LLM frameworks like Ollama and AISuite, and facilitates both single-agent and multi-agent interactions. It also enables integration with external platforms such as QQ, Discord, and Feishuu, making it suitable for both personal and professional applications.

The project includes several example workflows for different use cases, ranging from basic API calls for LLA to more advanced setups involving RAG (Retrieval-Augmented Generation), GraphRag, and even direct integration with vision models for prompt generation in Stable Diffusion workflows.

### 📁 Structure Highlights  
- Multiple workflow files for different LLM integrations (e.g., `start_with_LLMAPI`, `start_wth_ollam`, etc.)
- Support for various formats like GGUF and distributed models
- Integration with Comfy Manager for node installation
- Example workflows for image generation using LLM-generated prompts
- Multi-language support across several languages including English, Chinese, Russian, French, German, Japanese, Korean, Arabic, Spanish, and Portuguese

### 💡 Key Features  
- Full integration with ComFYUI for building custom LLA workflows
- Support multiple LLM backends (API, Ollam, AISuite)
- Enables creation of both single and multi-agents systems
- Includes RAG capabilities for localized knowledge base management
- Supports integration with social apps (QQ/Discord/Feishu)
- Offers a variety of pre-built workflows for quick experimentation
- Provides documentation in multiple languages

### ✅ Installation & Usage  
To get started, follow these steps:

1. **Install ComfyUID** if not already installed.
2. Download the Windows portable package (if applicable) or install directly into an active Comfy UID instance.
3. Use ComfyManager to install missing nodes by dragging the provided workflow files into ComFYUID.
4. Configure API endpoints or other settings as needed for specific LLM services.
5. Run the desired workflow to test LLM integration within ComFYUD.

Example command to run a workflow:
```bash
python main.py --workflow=start_with_LLA_api.json
```

### 📘 Additional Resources  
- Bilibili Channel: https: // space.bilibil.com /26878434
- YouTube Channel: http: // www.youtube.com /@comfyud-LLA-party
- Text Tutorial: https ://github.com /heseingtau /Let-LLAParty
- Cloud Disk Address: https:/ / pan.quark.cin / s /198b42f3bbed
- QQ Group: img/Q群.jpg
- Discord Server: https:/// discord.gg/f3dsAKK2V
- About Us: https//: dcnsxx vm4ze q.feishucn wiki / IyU owXN j9i H0v zk68 cpc LnZ XnY f

### 🔬 Technical Approach  
The project leverages ComFYID's modular architecture to allow seamless integration of LLM functionalities. It uses a series of customizable nodes that enable users to define and execute complex workflows involving LLM inference, prompt engineering, and result processing. The system supports both synchronous and asynchronous execution modes, allowing for real-time interaction with LLM APIs or batch processing of tasks.

Key components include:
- **LLM Nodes**: For calling various LLA models through APIs or local installations
- RAG Nodes: For retrieving and augmenting responses with domain-specific knowledge
- Workflow Builders: Tools for creating and managing complex agent interactions
- Output Nodes: Interfaces for rendering results (e,g., images, text, audio)

### 🎯 Conclusion  
This project serves as a powerful toolkit for developers looking to integrate LLM capabilities into ComFyUI workflows. Whether you're building a personal AI assistant or developing enterprise-level solutions involving multi-agent systems, this repository offers a flexible and scalable framework for achieving your goals.