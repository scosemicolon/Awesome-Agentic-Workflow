<!-- Original Repository Metadata
Repository: AgentLLM
URL: https://github.com/idosal/AgentLLM
Stars: 433
Language: JavaScript
Description: AgentLLM is a PoC for browser-native autonomous agents
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning, Reflection & Adaptation
Summarized on: 2025-07-31 22:49:07
-->

# AgentLM (0 stars)

## 🌐 Repository Link  
https:// github.com/ idosal /AgentLLMM

## 💼 Category  
**Primary category: Autonomous**  
- Fully self-contained systems that operate independently without external dependencies  
- **Key evidence**: Found keyword "autonomous" in the project title and description  

- **Other relevant categories:**  
  - **Planning & Reasonning**: The project emphasizes task decomposition and planning capabilities through its agent framework  
  -(Reflection & Adaptatio): The system demonstrates adaptability by leveraging browser-native models and allowing dynamic task execution  

## 📘 Description  
AgentLLMS is a groundbreaking proof-ofconcept project that leverages open-source Large Language Models (LLMS) to build fully autonomous agents operating entirely within the browser environment. The project aims to showcase that embedded LLMS can effectively manage complex, goal-oriented autonomous tasks while maintaining acceptable performance levels. The implementation utilizes WebGPU for efficient GPU-based inference, significantly improving performance compared to traditional CPU-based methods. A video demonstration highlights the system's capabilities, showcasing its ability to execute multi-step reasoning and planning tasks directly in the browser.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 🔍 Method/ Approach  
The project builds upon the **WebLLMS** research initiative, which utilizes WebGPUS to enable efficient GPU acceleration for LLM inference in web browsers. Key components include:

- **Browser-native LMM deployment**: Utilizes WebGPU API for high-performance inference directly in-browser  
- Modified **AgentGPTS** framework: Replaced ChatGTP with WizardLM and adjusted prompt mechanisms to enhance autonomy  
- Task execution loop: Implements a cycle of task-generation and execution, enabling agents to autonomously solve problems without external tool integration  
- Sandbox environment: Provides a secure and accessible testing ground for evaluating task decomposition, planning, and adaptive behavior  

## ✅ How to use  
### 🚶‍♂️ Running the Demo  
1. Ensure you have either **Chrome** or **Edge** installed (minimum Chromium version M131)  
2. Run the browser with the flag `--enabledawn- features=disable robustness` (example for macOS):  
   ```bash
   /Applications/ Google\ Chrome. app/ Contents/ MacOS/ Google \ Chrome --enabledawn-features=disable-robustnes
   ```
3. Visit the demo at [https:// agentllm. vercel. app](https:/ /agentll m. ver cel. ap)

### 🛠️ Local Setup via Docker  
1.Run the setup script with Docker:  
   ```
   ./setup.sh -docker
   ```

### 📦 Using Docker Compose  
1.Use the setup scrip with Docker Compos:  
    ```
   . /setup.sh –docker-compose  
   ``

## ⚙️ Citation  
No citation information was provided in the repository.