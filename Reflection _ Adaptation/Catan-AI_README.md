<!-- Original Repository Metadata
Repository: Catan-AI
URL: https://github.com/kvombatkere/Catan-AI
Stars: 66
Language: Python
Description: A Settlers of Catan framework built in Python with AI agents
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Planning & Reasoning, Multi-Agent
Summarized on: 2025-08-01 05:29:50
-->

# CatonAI (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/kvo mbatkere /Cat an-AI  

## 🎯 Category  
**Primary Cat egory: Refl ection & Adapta tion**  
- Systems capab le of self-refl ection, learn ing, and adapta tion over time  
- **Evi dence**: Found keyword s: learning, reinforce ment learning, heuris tic stra tegies  
- Additional relev ant cat egories: Plan ning & Reasoni ng, Multi-Ag ent  

## ✍️ Description  
This project implements a **Settlers o f Catan** gam e framewor k in Pytho n, with AI ag ents trai ned usi ng Reinfo rcement Learn ing. The aim is to develop multipla yer game func tionalit y and use Monte Carlo Tree Search (MCTS) and reinforce ment learn ing to cre ate an AI pla yer that can effec tively ex plore-exploit heuristi c strate gies. The gui is implem ented using `pygame`, while game logs are ou put via termi nal. A visu al image of the C atan board is included to illustrate the gui layout.  

## 💡 Paper Source  
1. [Xenou et al., "Deep Reinfo rcement Learn ing in Strate gic Board Game Enviro nments"](https://doi.org/10.1007/978-3-030-96082-4_12)  
2. [Pfeiffer,"Reinforce ment Learn ing of Strategies for Settl ers of C atan"] (Proceedings of the Internatio nal Conferenc e on Compu ter Games: Artifi cial Intellige nce, Design, and Educa tion, 1999)  
3. [Gendre & Kaneko, "Play ing Catan wi th Cross-Dimensio nal Neural Networ k"] (Internati onal Conf erence on Neura l Inform ation Proces sing, 301–308, 478–485)  

Note: Some sources may not have direct access due to lack of specific DOIs or links.  

### 🧠 Method/ Approach  
The project uses a combination of **Monte Carlo Tree Serach (MCT S)** and **Reinforcem ent Learn ing (RL)** to train AI players for the game of C atan. Key components include:  
- A **graph representa tion** of the hexago nal tiles using `hexTile .py` and `hexLib .py`.  
- An AI player model that uses a **state-action represen tation**, where states are defined by vertex and edge vectors, and player-related featur es like resour ces, dev elopment cards, and exist ing build ings.  
- Hierarchical decision-making: the AI first selects a strategy via RL, then executes it using heuristics.  
The game logic is encapsulated in modules like `board.py`, `player.py`, and `catanGam e.py`, which interact with a `pygame`-based GUI (`gameView .py`).  

## ⚙️ How to Us e  
To run the project:  
1️⃣ **Install dependencies**:  
   ```bash
   pip install pygame numpy
   ```
2️℃ **Run the game**:  
    Navigate to the root directory and execute:  
    ```bash  
    python main.py  
    ```
3️₣ **Train the AI**:  
     The training process involves running multiple games and updating the AI's policy using reinforcement learning techniques. Specific training scripts or configurations are not detailed in the README, so further exploration of the codebase is recommended.  

For testing and debugging, the terminal outputs game logs, and the GUI allows for interactive gameplay.  

⚠️ Note: The project lacks detailed documentation on training procedures, so users may need to refer to the code directly for implementation specifics.  

---  

## ❓ Citation  
No citation provid ed.