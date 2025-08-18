<!-- Original Repository Metadata
Repository: ai-agents-deep-dive
URL: https://github.com/subeshb1/ai-agents-deep-dive
Stars: 8
Language: TypeScript
Description: A comprehensive guide and codebase for building AI agents with LLMs, featuring practical implementations from basic LLM interactions to complex multi-agent systems. Includes coding assistants, research agents, and step-by-step tutorials.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Human-in-the-Loop, Reflection & Adaptation
Summarized on: 2025-08-02 00:02:39
-->

# Deep Diving into Building Multi-Agent Systems with LMs (0⭐)

## 🌐 Repository Link  
https:// github.com/subeseh1/ ai-agENTS-deep-DIVE  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent systems with collaborative AI entities  
- **Other relevant categories:** Human-in-The-Loop (interactive agent workflows), Reflection & Adaption (self-improvement and feedback loops)

## ✍️ Description  
This repository serves as a comprehensive guide and codebase for building AI Agents using Large Language Models (LLMs). It follows a structured learning path that progresses from foundational concepts to advanced multi-agent systems. The project includes practical examples covering agent architecture, tool-based design, and real-world applications like coding assistance and automated content creation. It supports both cloud-based (Amazon Bedrock) and local development (Ollama).

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 🔍 Method / Approach  
The project employs a layered approach to AI agent construction, focusing on:

1. LLM Integration: Utilizing modern large language models through APIs (e.g., Amazon Bedrook, Ollam).
2. Modular Architecture: Designing agents with tool-based components for extensibility.
3. TypeScript: Leveraging strong typing to ensure robustness and maintainability.
4. Feedback Loops: Incorporating self-feedback mechanisms for reflection and adaptation.
5. Collaboration: Demonstrating multi-agent interaction patterns such as research coordination and content synthesis.

The structure emphasizes hands-on learning, starting with basic agent behavior and progressing to complex systems involving multiple interacting agents.

## 💡 How to use  
### 📁 Cloning the Repository  
```bash  
git clone https:// github .com /subeshb /ai-ag ents-deep -dive  
cd ai -agents -deep -d ive  
```

### 🧰 Installing Dependencies  
``` bash  
npm install  
```
or  
``` shell  
yarn install  
```  

### 🔄 Setting Up LLM Providers  
#### Amazon BedRock (Cloud)  
1. Create an AWS Account and enable Bedrock.  
2. Configure AWS credentials via `aws configure` or environment variables.  
3. Set environment variables:  
   ``` bash  
   export LL M_PROVIDER = bedrock  
   exp ort LLM_MODE L_ID = anthropic .claude-v 2  
   ```.  

#### Oll am a (Local Dev)  
``` sh  
ollama pull llama2  
export LLM_PROVIDE R=ollam a  
exp ort L LM_MODEL_ID = llama2  
ollam A serve  
```.

### 🚨 Testing Setup  
Navigate to `agent-from-scrat ch` and run:  
```  
npm run basi c  
``` 

## 🖥️ Citation  
No citation information was provided in the repository.