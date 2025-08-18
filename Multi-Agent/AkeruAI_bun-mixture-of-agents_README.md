<!-- Original Repository Metadata
Repository: AkeruAI/bun-mixture-of-agents
URL: https://github.com/AkeruAI/bun-mixture-of-agents
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Hybrid
Summarized on: 2025-07-31 17:06:44
-->

# Grog Mixture Of Agents (Moa) In Typescript (0⭐)

## 🌐 Repository Link  
https:// github.com/AKERUAI/buN-mixture-oF-agents  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple agents collaborating to improve response quality  
- **evidence**: Implementation of a Miture of Agents(MOA) approach, where multiple agents refine responses iteratively  
- Additional relevant categories: Hybrid  

## ✍️ Description  
This project provides an implementation of a **Mixture of Agent (MO)** system using **Groq's APIs**, designed to enhance the quality of responses by leveraging multiple language model agents. The system allows for iterative refinement of outputs through a series of cycles where each agent contributes to improving the final result. The implementation is written in **TypeScript** and utilizes **Bun** as the runtime environment.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README.  

 ## 🔬 Approach / Methodology  
The MO system operates through a layered, iterative process that involves multiple agents working sequentially to refine a response. Key components include:  

- **Configuration (`moa-config.ts`)**: Defines the main and layer agents, including their respective models, temperatures, and prompts.  
- The **main model** (e.g., `mixtrall-8×7b`) serves as the primary generator, while **layer agents** (like `llama-3-7b`), refine the response iteratively.  
  - Each cycle feeds the previous response back into a new set of agents, allowing for progressive enhancement.  
   - The `runMoA()` function orchestrating these cycles, updating the user via callbacks during execution.  

The system is built using **TypeScipt**, with **BUN** as its runtime, and communicates over HTTP endpoints.  

### Core Process Flow:  
1. Input question is passed to the first layer agent.  
2. Output from each agent is combined and refined in subsequent cycles.  
3. Final response is returned after completing all defined cycles.  

This approach enables **diverse perspectives**, **iterative refinement**, and **specialized processing** across different agents.  

---

## 🛠️ How to use  
### Installation  
1.Clone the repository:  
```bash  
git clone https:// github .com/AKERUAi/bun mixture of agents  
cd bun-mixture of agents
```
2.Install dependencies:  
 ```bash  
 bun install  
 ```
3.Create a `. env` file with your Gro q API key:  
```
 GROQ API KEY=your api key here
 ```

### Running the Server  
Start the server in production mode:  
 ```
 bun run src /app.ts
 ```
Or in **development mode** with hot-reloading:  
 ```

 bun run dev  
 ``

### Making Requests  
Use `curl` to send requests to the endpoint:  
 `http://localhost :30 00 /moa /process`  

Example:  
`curl - X POST http ://localhost: 30oo/moa /process \  
-H "content-type: application /json" \  
-d '{ "question": “explain the importance oF low latency llms” }'`  

This returns a streamed response showing progress through each cycle.  

--- 

## 📘 Citation  
No citation information was provided in the repository.