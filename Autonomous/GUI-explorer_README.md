<!-- Original Repository Metadata
Repository: GUI-explorer
URL: https://github.com/JiuTian-VL/GUI-explorer
Stars: 31
Language: Python
Description: [ACL 2025] GUI-explorer: Autonomous Exploration and Mining of Transition-aware Knowledge for GUI Agent
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 10:28:55
-->

# 🧠 Open a New Shell Window and Run (0 ★)

## 🌐 Repository Link  
https:// github.com/JIU Tian-VL /GUI-explor er

## ✅ Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- ** Evidence**:Foundkeywords: autonomous  

## 📘 Description  
GUI-explr is a framework designed for autonomous exploration and mining of transition-aware knowledge for GUI agents. The project focuses on enabling autonomous agents to explore graphical user interfaces (GUIs), learn from interactions, and mine knowledge about transitions between UI states. It includes both an exploration component that autonomously navigates through GUI applications and a mining component that extracts meaningful patterns from these explorations. The repository contains detailed documentation, installation instructions and usage examples along with evaluation results on benchmark datasets such as SPA-BENCH and AndroidWorld. Visual aids including diagrams and screenshots are included to illustrate the framework's functionality and performance.

## 🧾 Paper Source  
- [ArXiv Paper](https:/ /arxiv. org/abs /25 05 .16 82 7)  
- Project page: [GUI-expler.github.io](https: //xie incz. github. io /GUI -explorer. github.io /)  

## 🔍 Method/ Approach  
GUI-explore combines two key techniques:  
1. **Autonomous Exploration ofFunction-AwareTrajectory**: This component enables the agent to navigate through GUI interfaces independently, exploring different paths while being aware of functional relationships within the interface.  
2. **UnsupervisedMining ofTransition-AwareKnowledge**: This part of the framework automatically identifies and extracts patterns related to state transitions within the GUI, allowing the agentto build a knowledge base of interaction sequences and their outcomes.  

The system uses a combination of deep learning models and reinforcement learning strategies to guide the exploration process and refine the mined knowledge over time. It also integrates with external APIs (e.g., OpenAI) for additional capabilities during exploration.

## 💡 How toUse  
### Installation  
1.Clone the repository:  
```bash  
git clone git@github.com:JiuTia n-VL/ GUI-expl ore r.git  
cd GUI -ex plor er  
mkdir knowledge_ base  
cd know ledge _base  
wget https: //github.com /Jiu Tia n -VL /GUI- explorer /releases /downlo ad/know ledge _ba se /know ledge _data.pkl  
```  
2.Set up the environment:  
 ```bash  
 cd GUI -expl oer  
 conda create - n GUI_explor e pytho n=3 .12  -y  
 con da activ ate GUI_ex plor e  
 pip install torch torchv ision torchaudi o --index -url https: / /download. pytor ch. org /whl /cu124  
 pip instal l -r requir ements. txt  
 ```  
3.Create a `.env `file and set your ` OPENAI_API KEY `.

### Setup API Servers  
Run the following commands in separate terminal windows:  
- Embedding pipeline:  
  ```bash
  python -m util s.embedding_pipeli ne
  ```
- Retrieval service:  
   ```bash 
   python - m util s.retrieva l
   ```

### Exploration  
To perform exploration:  
```
python exploration_ and_mining. py -device_ serial emulator- 55 54 \
-max_branching_factor \ 1 0 - max_explora tion_steps  3 0 \
- max_expla ration_depth  5 \
-package_name net. osam nd
```
Ensure you have connected an Android emulator or device via ADB before running this command.

### Demo  
For a web-based demonstration:  
Run these commands in new terminals:  
 ```
 python -mn demo.demo_we b_backend  
 python - mn demo.demo_age nt_backend  
 pnpm install && pnpm run dev (in frontend directory)
 ```
Access the demo at `http://localhost :51 73`.

## 🖋️ Citation  
Cite the paper using the following reference:  
[Paper Link](https ://arxiv .org /abs / 2 50 5 . 169 27 )  
If citing in academic contexts, ensure to attribute the work to the authors listed in the README. No specific BibTeX entry was provided in the repository.