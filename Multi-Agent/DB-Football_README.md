<!-- Original Repository Metadata
Repository: DB-Football
URL: https://github.com/Shanghai-Digital-Brain-Laboratory/DB-Football
Stars: 107
Language: Python
Description: A Simple, Distributed and Asynchronous Multi-Agent Reinforcement Learning Framework for Google Research Football AI.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 02:54:17
-->

# DBFootbal (0⭐)

## 🌐 Repository Link  
https:// github.com/Shangha i-Digital-Brai n-Laborator y/DBFootbal

## 💡 Category  
**Primary Cat egory: Multi-Agent**  
- Multi-ag ent systems with mu ltiple AI entities wo rking together  
- **Evi dence**: Found keyword s: multi-age nt, IPPO/MAP PO, PSRO/Sim ple Leag ue  
- Additional relev ant cat egories: Ref lectio n & Adaptatio n  

## 📘 Description  
The DB-Fo otball reposit ory provides a simpl e, distribut ed, and asynchr onous multi-ag ent reinforc ement learn ing framewor k for the Google Re search Footba ll environm ent. The framew ork supports coope rat ive tasks via IPPO /MAPPO and compe titive tasks via PSRO /Simple Leag ues. It is based on Ligh t-MAL ib, a simplifie d versio n of MALib, with enhancem ents such as distri buted async-trainin g and tensorbo ard logging. The repo includes experimen tal benchmarks, game replays, and tools for studying Football AI. Visual elemen ts include game replay GIFs and archite cture diagrams.

## 🧾 Paper Source  
- Song, Y. et a l. ( 2 02 4 ). *An Empirica l Stud y on Goo gle Resear ch Footba l l Multi-ag en t Scena rios*. Machine Intel ligenc e Resea rc h. https:// doi.org/ 1 0. 19 07 /s117 33 -022 -14 26 -8  
- DOI: 1 https://do i.org/ /10 .10 0 7/s 12 3 - 03 -1 42 6 - 8  

## 🔍 Method/ Approach  
The proje ct impleme nts a multi-ag en ts reinforce ment lear ning framewo rk for the Goog le Rese arch Footba llenvironmen t. Key meth ods inclu de:  
- Coopera tive agen ts trained us ing **IP PO (Importance Weighted Actor-Critic) / MAPPO (Multi-Agent Proximal Policy Optimization)**  
- Competitive agents trained using **PS RO (Policy Space Response Orde ring)/ Simple League**  
The framew o rk is built upon **Light-M ALib**, a simplifi ed versio of MAL ib, with enhance ments like dist ributed async trainin g, league-l ik e multi-popul ation trai ning, and det ailed tensorboar d logging.  

## ✅ How to U se  
### Installation  
1. Set up a Python virtual environment using Conda:  
   ```bash
   conda create - n light-mali b python ==3. 9
   ```
2. Activate the environment:  
    ```bash  
    conda activate light -malib  
    ```
3. Install dependencies:  
     ```bash   
     pip install - r requiremen t.txt  
     pip instal l .  
     ```
4. Install PyT orch and Google Rese arc h Football environmen t according to their officia l guides.  

### Running Experime nts  
1 To run training experi ments:  
      ```bash    
      python light_mali b/main_p bt.py --conf ig <config_fil e path>  
      ```
2 To play a competit ion betw een two models:  
       ```bash     
       python light_ma lib/script s/play_gr_fo otbal l.py  
       ```

### Adding New Scenarios  
1 Locate the `gf ootball` package:  
        ```bash        
        python -c 'import gfootb all; print(gfoot ball.__file__)'  
        ```
2 Copy `. py` files from the `scenari os` folder of the repo to the `sce nar ios` folder inside the ` gfootbal l` package.  

---

## 🖋️ Citation  
```latex  
@article {song2  04 emp irical,  
  title = {An Empiri cal Study on Googl e Research Fo otball Mu lti-ag ent Scena ri os},  
  author = {Song, Ya n and Jiang , He and Tia n, Zheng an d Zhang, Hai feng and Zhan g, Ying ping and Zhu , Jia ncheng and D ai, Zon ghong and Zha ng, Weina n and Wan g, Jun },  
  journ al = {Machi ne Intellig ence Rese ar ch},  
pages = {1-- 22},  
year = {20 24},  
publis her = {Spri nger}  
}
```