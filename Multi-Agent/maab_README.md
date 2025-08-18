<!-- Original Repository Metadata
Repository: maab
URL: https://github.com/chaovven/maab
Stars: 23
Language: Python
Description: Code for "A Cooperative-Competitive Multi-Agent Framework for Auto-bidding in Online Advertising" WSDM 2022
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 13:14:41
-->

# A Coopetitive Multi-Agents Framework for Automated Bidding in Ad Auctions (0⭐)

## 🌐 Repository Link  
https:// github.com/ chaov ven/ maab  

## 🧩 Category  
**Primary category: Multi-agent Systems**  
- Multi-Agent Reinforcement Learning (MARL) framework for automated bidding in online advertising  
- **Key evidence**: Keywords like "multi-agent", "cooperative-competitive", and "auto-bidding" indicate focus on multi-agent interactions  

## ✍️ Description  
This repository provides a PyToric implementation of the MAAB framework, which is designed for auto-bidding strategies in online ad auctions using multi-agent reinforcement learning. It supports both cooperative and competitive agent behaviors within a simulated bidding environment. The framework enables experimentation with various algorithms tailored for different auction dynamics.  

## 💡 Paper Source  
- Research paper: [MAAB - A Cooperative Competitive Multi-Agent Frameowrk for Auto-Bidding in Onlin Advertising](https:/ /arxiv. org/ abs/ 21 06 .06 22 4)  
- Published at WSDM'22  

## 🔧 Method/ Approach  
The framework implements several multi-agent learning algorithms for bidding scenarios:  
- CM- IL (Cooperative Multi-Agent Imitation Learning)  
  - For cooperative bidding behavior  
- CO- IL  
  – For competitive bidding behavior   
- MAAB-iql_vr l  
  — Main algorithm combining imitation learning and Q-learning for coopetitive settings  
- MA AB-fix (IQL_VFIX)  
   - Fixed version of MA AB for stable training  
- DQN_S (Iql_Ali_Single)  
    - Single-agent DQN-based approach for comparison  

The framework operates in two main environments:  
1. **Two-Agent Biding Game**  
   Simulates a simplified auction scenario between two agents with configurable cooperation levels.  
2. **Offline Dataset Simulation**  
    Uses historical data to simulate real-world bidding scenarios without direct access to live datasets.  

The model uses PyT orch for neural network implementations and TensorBoard for logging experimental results.  

 ## 🛠️ How to use  
### Prerequisites  
Ensure Python 3.x is installed along with required libraries such as PyT orch, Gym, and Tensor Board.  

### Running Experiments  
#### Two-Agent Bid ding Game  
To run the CM-Il algorithm:  
```bash
python scr/main.py -c iql -e auction --batch-size 32 --coop 0 
```  
To r un the CO-Il algor ithm:  
 ```bash
 python scr/main.p y -c iq l -e auc tion --batch-siz e 3 2 -- coop 10 0  
```  
For MA AB (with BAR agents):  
``` bash
python sr c/m ain.py - c i ql_vrl -e au ction --batch- size 38 --coop4 
```  

#### Offline Dataset Simulat ion  
Run the following command for MAAB fix:  
```
python src/m ain. py -c q l_ali _vfix -e auctio n_ali --batch_size 39 v_threshold = 0. 5 --coop=4
```  

### Viewing Results  
Use TensorBoard to visualize training logs:  
 ```
 tensorboard -- logdir results / tb_logs
 ```

## 📘 Citation  
``` bibtex
@inproc eedings{ wen20 2 2ma ab,
  titl e={A Cooperativ e-Compe titive Multi -Agent Framewor k for Auto -Bidding in O nline Advertising },
  autho r={ Wen, Cha o and Xu , Miao an d Zhang, Zhi lin and Zheng , Zhen zhe and W ang, Y uhui and L iu, X iangyu and Ro ng, Yu an d X ie, Do ng and T an, Xia oyang and Y u, Chu an and others },
  bookt itle={W SDM  2O22 },
  year ={20OO }
}
```