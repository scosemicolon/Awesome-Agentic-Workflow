<!-- Original Repository Metadata
Repository: dfac
URL: https://github.com/j3soon/dfac
Stars: 32
Language: Python
Description: [ICML 2021] DFAC Framework: Factorizing the Value Function via Quantile Mixture for Multi-Agent Distributional Q-Learning
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Multi-Agent
Summarized on: 2025-08-01 10:18:29
-->

# Distributiontal Value FunctionFactorization (DFA) Framework(0 ⭕)

## 🌐 Repository Link  
https:// github.com/j 3soon /dfac  

## 🧩 Category  
**PrimaryCategory: Multi-Agent**  
- Systems designed for multi-agent environments, focusing on cooperative or competitive interactions  
- ** Additional relevant categories:** Reinforcement Learning, Distributional RL, Value Function Approximation  

## ✍️ Description  
This repository contains the official implementation of the **Distributional ValueFunction Factorization** (DF AC) framework, introduced in the ICML  21 paper titled *"DFAC Framework : Factorizingthe Value Functionvia QuantileMixture forMulti-Agent DistributionaQ-Learning"*. The framework aims to improve multi-agent reinforcement learning by factorizing the value function into distributional components, enabling more efficient and effective decision-making in complex environments like StarCraft II.  

The repository includes Docker-based setup instructions for easy reproduction of experimental results, as well as commands for running various multi-agent algorithms such as IQL, VDN, QMix, DIQL, DDM, and DDN. It also provides links to related papers and an extended version published in JMLR 23.

## 📘 Paper Source  
- [ICML20 2 1] [DFACFramework: Factoriz ing theValue Function viaQuantile M ixture forMulti-Agent DistributionalQ-Learnin g](http s://proce edings.ml r.p ress/v1 39 /sun21 c.html)  
- Extended version published at [JML R 223](https ://github.com /j3so on /df ac-extend ed)  

## 🔧 Method/ Approach  
The DFAC framework introduces a novel method for multi-ag ent reinforcement learning that factorizes the value func tion into distribution al components using quantile mixtures. This allows for more precise modeling of uncertainty and enables agents to make decisions based on distributional estimates rather than just point estimates. Key aspects include:  

- **Distributiona l Q-Learn ing:** Extends traditional Q-learning to model the full distribution of returns instead of just their expected values.  
- Quantile Mixtures: Combines multiple quantiles to approximate the distribution of value functions, improving robustness and adaptability.  
  - This approach helps agents better handle uncertainty and learn optimal policies in complex, dynamic environments.  
  
The framework supports various multi-ag en t algorithms, including IQL (Independent Q-Lear ning), VDN (V-Function Decomposition), QMix (QMIX), DIQL (Decentralized Independent Q-L earning), DDM (Decomposable Distributional Model), and DD N (Decen tralized Distributional Network).  

## 💡 How toUse  
### Prerequisites  
- Install Docker, NVIDIA-Docker, NVIDIA Container Runtime  
- Refer to [installation guide](https: //j3 soon.com/ cheatsheets /getting -started -with -python/#docker -containers) for detailed instructions  

### Setup Steps  
1. Clone the repo:  
   ```bash  
   git clone https: //github.com/ j3soon /df a c.git  
   cd dfac  
   ```

2. Download and extract StarCraft2. 4. 10:  
    ```bash
    wget http:// blzdists c2-a. akamaihd.net/Linux/SC 2 .4. zip  
    unzip -P iaagree tothee ula SC2 . 4 .10 .zip  
    mv SC2 4 1 0.zip ..  
    ```

3. Build Docker Image:  
     ```bash   
     docker build . - -build- arg DOCKER BASE =nvcr.io /nvidia /tensorflow:1 9.  12 -tf1 -py3 - t j3 so on /dfa c:1 .0  
     ```

4. Launch Docker Container:  
      ```bash    
      docker run --gpu s all \  
          --shm -size=1 g --ulim it memlock =-1 -- ulimit stack =67 11 88 64 \  
           -- rm \  
            -it \  
             -v "$ (pwd ) "/ pymarl:/ root /p ymarl \  
              -v"$ (pwd )" /results:/ results \  
               -eDISPLAY =$ DISPLAY \  
                -- device / dev / snd \  
                 j3 soon /df ace:10 / bin / bash  
      ```

5. Run Quick Test:  
       ```bash     
       cd / root / pymarl  
       python3 src / main.py -- config= ddn -- env -config=sc2 wit h env_args .map_name= 3m  t_max =50 00  0  
       ```

### Running Experiments  
To reproduce experiments from the paper, use these commands:  
```bash  
#  3 s5 z_vs_ 3  s6 z  
python3 scr /main.py --conf ig=i ql --env -config= sc2 wit  h env_arg s.map_name =3s 5z _vs_  4s6 z rnn_hidd en_dim= 51 2  
python 3 scr/m ain.py --con fig= vdn --env-con fig= sc 2 withe nv_args.map_n ame=  5s6  z rnn_hidden_di m=1  8  
python   3 src/m ain .py --config = qmix -- env-con fig=sc2 w ith env_args.ma p_name=   5 z_v s_ 6z rn n_hidden_d im=1   28  
...  
```

## 🖋️ Citation  
For citations, please refer to:  
- Original Paper: [IC ML 2   1 ] [DF AC Framewor k: Factor izi ng the Value Functio n via Quan tile Mixture fo r Multi-A gent Distributio nal Q-L earn ing](https s:// proceedings.ml r.pres s/v1   /sun 2 c.html )  
-Extended Version: [J MLR  6  9 ] [DFA C Framework: Extended Version](https  :// github.com / j3 soo n /df  ac-extended )

If citing this repository, please note that no specific BibTeX entry was provided in the README. You may cite the original paper as the primary reference.