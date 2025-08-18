<!-- Original Repository Metadata
Repository: open_ei
URL: https://github.com/ValedL/open_ei
Stars: 8
Language: Elixir
Description: Demo of LLM models' potential to serve as autonomous self-healing agents inside mission critical applications.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 23:25:56
-->

# OpenElixir Intelligence Project (0⭐)

## 📘 Repository Link  
https:// github.com/VailedL/open ei

## ✅ Category  
**Primary category: Autonomous**  
- Systems that operate independently without human intervention  
- **Key evidence**: The project demonstrates autonomous self-repair capabilities in Elixir applications  

## 🧾 Description  
This project showcases the use of large language models (LLM) like GPT4 to implement autonomous self healing agents within mission-critical applications. It includes two main components:  
1. **OpenEI (Open Elixir intelligence)**: A tool that generates valid Elixir codes upon user request and validates them dynamically.  
2. **openeshi (Open elixir self-heal ing intelligence)** : An agent that detects exceptions in running applications, analyzes the issue, and automatically applies fixes via hot reloading.  

The project features a web interface allowing users to interact with these agents, along with visual aids such as a Mermaid.js diagram illustrating the interaction flow between the agents and the application runtime environment.  

## 🔍 Paper Source  
No paper sources were mentioned in the documentation.  

### 🧠 Method / Approach  
The project employs a combination of Llama-like model inference and dynamic code evaluation techniques to enable autonomous behavior in Elixr applications. Key aspects include:  
- Utilization of GPT3.5 or GPT 4 for generating and suggesting code solutions  
- Dynamic validation of generated code using `code.eval_string`  
- Hot reloading of corrected code via `code.compile_string` when exceptions occur  
- Integration with OpenAI APIs for external model inference  
- A modular design separating the self-healer (`openesh`) from the code generator (`openei`)  

The system operates in a closed-loop process where the self healer continuously monitors for exceptions, sends relevant context to the code generation module, and applies fixes once validated.  

A Mermaid sequence diagram illustrates the communication flow between different components including the application, the self healing agent, the context repo, and the code evaluator.  

#### 💡 Technical Highlights  
- Uses `Code(eval_string)` for real-time code validation  
- Implements hot reloads via `Compile_string` for live updates  
- Integrates with OpenAPI for external LLM inference  
  

## ✨ How to use  
### Prerequisites  
- An active OpenAI account with access to GPT models (preferably GPT -4)  
- Set up the OpenAI api key in your terminal before starting the app:  
```bash
export OPENAI API KEY="your_api_key_here"
```  

### Installation & Setup  
1) Clone the repository:  
   ```bash
   git clone https:// github .com/Valedl/open_e i
   cd open_ei  
   ```
2) Install dependencies:  
    ```bash  
    mix deps.get  
    ```
3) Start the Phoenix server:  
     ```bash   
     iex - S mix ph x.server  
     ```

### Usage Examples  
- Access the application at http://localhost :40 00  
- Try out the code-generation feature by typing questions like "How do I reverse a List?"  
- For the self -healing functionality, open two browser tabs, enable the self- healing agent on one tab, and trigger exceptions on the other to see automatic fixes in action  

## ⚙️ Citation  
No citation information was provided in the repository.  

---  
Note: This project appears to be more of a demonstration or prototype than a fully production-ready system, given its limited star count and lack of detailed documentation beyond the README.