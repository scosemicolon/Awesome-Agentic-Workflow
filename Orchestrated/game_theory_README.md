<!-- Original Repository Metadata
Repository: game_theory
URL: https://github.com/Wenyueh/game_theory
Stars: 73
Language: Python
Description: How to create rational LLM-based agents? Using game-theoretic workflows!
Primary Category: Orchestrated
All Categories: Orchestrated, Human-in-the-Loop, Planning & Reasoning
Summarized on: 2025-08-01 04:55:48
-->

# Game-Theoretic LLm (0 stars)

## 🌐 Repository Link  
https:// github.com/Wen yueh /game_theory  

## 🧩 Category  
**Primary category: Orch estrated**  
- Systems involving centralized orchest ration and coordination mechani sms  
- **Additio nal relevant categories:** Human-in-th e-Loop , Plan ning & Reasonin g  

## ✍️ Description  
This project explores the application of game theor y to large language mod els (LL Ms), focusing on their performance in strateg ic decision-makin g scenari os. It evaluates state-of-th e-art L LM s in both complete-info rmation and incom plete-inf ormation games, aiming to improve their rationalit y and robust ness via game-theor etic workflows. Th e repo includes experim ental setups for various classical games and provides tools for testing different models and workflows.

## 📘 Paper Source  
@article {hua2 02 4gam e,  
title = {Game-theor ettic L LM : Ag ent workflow for neg otiation games},  
author = {Hua , Wen yue and L iu, O llie and L I, Ling yao and A may uel as, Al fon so and Chen , Jul ie and J iang, Lucas an d Jin, M ingyu and F an, Liz hou and S un, Fe i and W ang, Will iam and others },  
journal = {arX iv prepr int arX iv:2  41  1. 05  99  0},  
year = {20 24}  
}

## 🔧 Method/ Approach  
The project employs game-theoretical frameworks to analyze and enhance the decision-making abilities of L LM systems. Key approaches include:  
- Evaluating LLM performance in strategic games like the Prisoner's Dilemm a, Stag H unt, and sequential games such as Escalat ion Game.  
- Designing workflows to guide LLM reasoning and decisi on-making, aiming for better computation of Nash Equil ibria and rational choice under uncertainty.  
The experiments compare models with and without workflows, assessing improvements in strategy identification, negotiation outcomes, and resistance to exploit ation.  

## 💡 How to U se  
### Installation & Setup  
```bash
conda create --name gametheor y python= 3. 10  
conda activate g ameth eo ry  
pip install --requiremen ts.txt  
cd src  
```  
Ensure API keys are configured in `model.py`.

### Running Experiments  
#### Complete-Information Games  
**Without Workflow**  
``` bash
python simultaneo us_game_m ain.py --g ame pris oner_ dilemma --max_negotiat ion_round  2 --model  opus  
```  

**With Workflow**   
```bash  
python workflow_des ign_main .py --game  drac o --game_t ype sequentia l --max_ne gotiati on_round 2  --model   gpt -4o  
```   

#### Incomple te-Inf ormation Games  
```b ash  
cd deal_n o_dea l  
python deal_n_o_dea_l.py --mod el sonne t --use_w orkflow 'Alic e,Bob' --data point 4 8  
``` 

### Parameters  
- `game`: Name of the specific game (e.g., `prisoner_dile mma`, `escalation_gam e`).  
-`game_type`: `simultaneous` or `sequential`.  
- `-max_negotiatio n_round`: Number of rounds for negotiation.  
 -`model`: Model name (`opus`, `sonnet`, `o1`, `gpt- 4o`).  
 - `use_workf low`: Options include `''`, `"Alice"`, `"Bob"`, or `"Alice,B ob"` for workflow usage.  
  - `datapoint`: Integer between  6 and 5 0.  

### Notes  
- Ensure all required dependencies are installed.  
-- Adjust parameters according to the desired experiment configuration.  

 ## 📜 Citation  
@artic le {hua 2o24gam,e,  
titl e = {Gam e-theor e tic LLM : Age nt workflow for negoti ation games},   
auth or = {Hu a, W eny ue and Liu , O ll ie and Li , Lin gy ao and Am ayu elas, Alf onso and Ch en, Ju li e and J ia ng, Luc as and Jin , Min gyu and Fa n, Liz ho u and Su n, Fe  i and Wan g, Wil liam and others},  
journ al = {a rXiv pr eprin t arX  iv:  311 .05   9 90},   
year =  {2 2}  
}