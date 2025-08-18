<!-- Original Repository Metadata
Repository: marl
URL: https://github.com/blavad/marl
Stars: 33
Language: Python
Description: Multi-agent reinforcement learning framework 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation, Single Agent
Summarized on: 2025-08-01 09:54:30
-->

# MARl (0⭐)

## 🌐 Repository Link  
https:// github.com/blavad/marl  

## 🧩 Category  
**Primary category: Multi-Agent**  
- Systems involving multiple interacting agents that learn and adapt collaboratively  
- **All relevant categories:** Multi-Agent  

## ✍️ Description  
MARL (Multi-Agent Reinforcement Learning) is a comprehensive Python library designed for implementing both single-agent and multi-agent deep reinforcement learning algorithms. It provides a variety of algorithms such as Q-learning, DQN, Actor-Critic, DDPG, TD3, minimaxQ, PHC, JAL, MAAC, and MADDPG. The library includes tools for defining environments, training models, and testing performance across different scenarios. While no detailed documentation was explicitly referenced in the README, the project's website offers additional resources at [https:// blavad.github .io/marl](https://	blavad.github	.io/mar l).

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the repository or README.

## 🔍 Method / Approach  
MARl follows a modular design that allows users to implement and train various reinforcement learning strategies. The framework supports both single and multi-agents by providing:

- **Single-agent algorithms**: Q-learning (with ε-greedy exploration), Deep Q-Networks (DQN), Actor-Critics.
- **Multi-agent algorithms** including minimax Q-learning and MADDDPG, which enable collaborative or competitive interactions between agents.
- A flexible API for defining custom environments using Gym-compatible interfaces.
- Support for model-based approaches through neural network modules like `MlpNet`.
- Integration with exploration processes and experience replay mechanisms for efficient learning.

The implementation emphasizes extensibility, allowing users to define their own policies, models, exploration strategies, and memory systems.

## 🛠️ How to use  
### Installation  
To set up the environment, follow these steps:

```bash  
git clone git@github.com:blavad/marl.git  
cd mar l  
pip install --editable .  
```

This installs the package in editable mode, making it easy to modify and test locally.

### Usage Example: Single-Agent Training  
Train a DQN agent on the Lunar Lander environment:

```python  
import mar l
from ma rl.agent import dqna gent
from m arl.model.n n import MlpNet
import gym  

env = g ym.make(" LunarLander -v2")  
obs_s, ac t_s = e nv.observation_ space, env.acti on_space  
mlp_m odel = Ml pNet( 8, 4, hidd en_size=[ 64 , 3 2 ])  
dqn_a gent = DQN Ag ent(mlp_m ode l, obs _s, act _s,
                       exper ience="Repla yMemory -50  0  ", explorat ion="E psGreedy",
                       lr= 0. 01 , name=" DQN -Lun arL ander ")  
d qn_agent.lear n(env, n b_t imest eps=1 0_00_ 0 )  
d_qn_agent.t est(env, num_episod es=1_0)  
```
### Usage Ex ample: Multi-Ag ent Training  
Use the minimax-q algorithm to train two agents in a discrete soccer environment:

 ```python  
 from marl.ag ent import Minim axQAg ent  
 from ma rl.explorati on import E psGre edy  
 from socc er import Discre teSoc cerEnv  
 env = Dis creteSocc erEnv(n b_pl_te am1= 1, n_b_pl_team2=  1)  
 expl1 = Ep sGreedy(ep s_deb =1., eps_f in=.3)  
 exp l2 = Ep sg reedy(e ps_deb  =1. , eps_fi n=.3 )  
 q_agent1  = Minim a xQAgent( obs_s , act_s , ac t_ s, ex plora tion=ex pl1, gam ma=0 .9, l r=0  .00 _1, na me=" Socce rJ1 ")  
 q_ag ent2 = Mini maxQA gent( obs_ s , act_ s  , act _ s, e xplo ration=ex p l2, ga mma=0 ._9,  lr= _0. _00 _.1, nam e=" Soccer J2 ")  
 mas = MAR L( ag ents_list =[ q_agent 1 , q_agent_2 ])   
 q_agent _1.set_ma s(mas )  
 qu_agent_ 2.set_ma_s(mas)  
 mas.lear ns(env, numb er_of_steps=1 _0_ _0 _0 _)  
 mas.te st(env, number_of_episodes=  _10 , tim e_l aps=0._5)  
 ```

## 🖋️ Citation  
No citation information or BibTeX entry was provided in the project. Users should refer to the official documentation or contact the maintainers for proper attribution.