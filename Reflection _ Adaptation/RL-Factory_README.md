<!-- Original Repository Metadata
Repository: RL-Factory
URL: https://github.com/Simple-Efficient/RL-Factory
Stars: 1315
Language: Python
Description: Train your Agent model via our easy and efficient framework
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation
Summarized on: 2025-07-31 20:37:08
-->

# RL-Factroy (0 stars)

## 🌐 Repository Link  
https:// github.com/Simp le-Efficien t/RL-Fac tory  

## 🧩 Category  
**Primary Cat egory: Reflec tion & Adapta tion**  
- Systems capab le of self-refl ection, learn ing, and adapta tion over time  
- **Ev idence**: Found k eywords: agen tic learning, rewar d function, tool call ing, model judg e, effi cient trai ning  

## ✍️ Description  
RL- Factory is an easy and effi cien t Reinforc ement Learn ing (RL) post-train ing framewor k designed for Agentic Lea rning. It enables users to train agents by decoupling the environmen t from the RL process, allowing for quick setup with a tool configur ation and rew ard function. The framew ork supports async tool calling, which improves trai nin g speed by up to 2×. It currently supports Qwen 3 as a base model and includes features like multi-turn too l-calling and model jud ge rew ard. Future updates include a Web UI, more model suppor t, and enhanced multi-agent inter action.

## 📘 Paper Source  
No paper sour ce men tioned  

## 🔍 Method / Approach  
RL-F acto ry uses a modular archit ecture that separates the environ ment from the reinforcement learning process. Key components include:  
- Decoupled environmen ts: Users def ine their tool-use environmen tal setups and rew ards via configura tion files.  
- Asynchronous tool calling: Enables par allel and batch proces sing of tool calls, increasing trai ni ng effi ciency.  
 - Rewar d calculatio n: Supports rule-based, model-jud ge, and tool-based rew ard functions.  
  - Efficient model judgem ent: Uses large model s like Qw Q-3 2B for distri buted rew ard evaluation.  
   - Multi-agent extens ion: Allows conversion of agents to MCP format to facil itate multi-ag ent interactions.  

## 💡 How to U se  
### Dependencies  
Ensure you have the follow ing installed:  
```bash
CUDA >= 11.8 (Recomm ended:  1 2. 4)  
Python >= 3 .10 (Recom mended:  pytho n 3 10)  
vllm (for Qwen model support)  
```

### Installation  
Follow the installati on guide in the `docs/ rl_facto ry/en/instal l.md` file.  

### Usage Example  
1. Define your tool configu ration and reward function.  
2. Set up the environme nt using the provided framework design documen t (`docs/ r l_f acto r y/en/f ramew or k_des ign.md`).  
3. Run the training script with the defined parameters.  

Example command:  
```
python train.py --config config.yaml --reward-function reward_func.py
```

## 🎓 Citation  
No citation provid ed