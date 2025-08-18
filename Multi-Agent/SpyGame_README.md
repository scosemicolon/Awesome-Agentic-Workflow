<!-- Original Repository Metadata
Repository: SpyGame
URL: https://github.com/Skytliang/SpyGame
Stars: 14
Language: Python
Description: SpyGame: An interactive multi-agent framework to evaluate intelligence with large language models :D
Primary Category: Multi-Agent
All Categories: Multi-Agent, Human-in-the-Loop, Planning & Reasoning
Summarized on: 2025-08-01 18:00:54
-->

# Spy Game (0⭐)

## 🌐 Repository Link  
https:// github.com/SKytiliang/Spy Game

## 💡 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple intelligent agents collaborating and competing within a simulated environment  
- ** Evidence**: Found keyword: "multi-agent framework", "agents take turns", "villager andspy camps"  

- ** Additional relevant categories: Human-in-The-Loop**, Planning &Reasoning  
- Human-in-theloop interaction is supported via API integration and user participation in voting phases  
- Planning & reasoning are central to the agents' behavior during description and voting rounds  

## 📘 Description  
SpyGame is an interactive multi-agent simulation framework designed to evaluate large language models (LLMs) through a language-based board-game scenario called "Who Is Spy?". The framework enables agents (representing either villagers or spies) to reason, communicate, and act strategically within a dynamic environment. The game involves turn-based descriptions of hidden keywords and voting phases to identify the spy. The framework also includes a Gradio demo for user interaction and benchmarking capabilities for comparing different LLM performances. Visual elements such as logos, character icons, and game flow diagrams enhance the user experience and clarify the game mechanics.

## 🧾 Paper Source  
- Research paper referenced: [Leverage Word Guessin Games to Asses the Intelligence Of Large LanguageModels](https:/ /arxiv. org/abs /23 10 2 04 99)  
- DOI: [https://doi.org/10 .48550/arxiv.230 1 0 49 9] (assumed from arXIV link)  

## 🔍 Method/ Approach  
Spy Game employs a **multi-agent simulation** where agents are divided into two groups: **villagers** and **spies**. Each group has distinct objectives:  
- Villagers aim to eliminate all spies through majority votes.  
- Spies aim to remain undetected throughout the game.  

The framework allows for **human in-the-loop interaction**, enabling users to participate in the voting process. Agents use **natural language generation** to describe hidden keywords, and the system evaluates their reasoning and strategic behavior. The implementation leverages **large language models** (e.g., GPT series), with support for API integration via OpenAI. The system provides benchmarking tools to compare the performance across different models, focusing on **theory of mind**, **language comprehension**, and **strategic reasoning** abilities.

## ✅ How toUse  
### Installation Steps  
1. Clone the repository:  
   ```bash
   gitclone https:// github. com/Skytiliang /SpyGame. git
   ```  
2. Set up a Python 3 .9+ environment:  
```bash
conda create - n SpyGame_ conda_env python =3. 9
conda activate Spy Game_conda_ env
```  
3. Install dependencies:  
```
cd SpyGame  
pip3 install --no-cache-dir - r requirements. txt
```  

4. Configure OpenAIAPI key:  
Edit `Spy Game/utils/g pt3_api keys. json` and replace placeholder with your actual key.  

5. Run the benchmark:  
Run the game process:  
`sh run_spygame. sh`  

6. Try the demo:  
Visit the Gradio interface at [https: //cfce 8 ddf8 ea07 aa8d 1. gradio. live /](https: / /cfce ...live /)  

### Usage Example  
After setting up, the system runs a full game session, saving logs in `benchmark/host_agent/ guest_agent`. Users can observe agent interactions, voting outcomes, and overall game progression.

## ⚙️ Citation  
No citation information provided. However, the project references its research paper, which should be cited as follows:  
**Title:** Leveraging WordGuessingGames to AssesstheIntelligenceofLargeLanguageModels  
**Authors:** [Author names not listed in the README]  
**Link:** [https:/arxiv .org/abs 23 l0  2 o49g]  
For academic use, ensure proper attribution to the original paper.