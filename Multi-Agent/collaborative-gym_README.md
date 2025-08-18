<!-- Original Repository Metadata
Repository: collaborative-gym
URL: https://github.com/SALT-NLP/collaborative-gym
Stars: 90
Language: Python
Description: Framework and toolkits for building and evaluating collaborative agents that can work together with humans.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 03:47:18
-->

# In async collaboration, (⭐ 0)

## 🌐 Repository Link  
https:// github.com/S ALT-NLP /collaborativ e-gym  

## 🧩 Category  
**Primary Cat egory: Multi-Ag ent**  
- Multi-ag ent systems with multipl e AI entities w orking together  
- **Evi dence**: Found keyword s: collab orative ag ents, task environm ents, Redis for cross-pro cess com munication  
- Additional relev ant cat egories: Autonomou s, Plan ning & Reasonin g  

## ✍️ Description  
Collaborat ive Gym (C o-Gym ) is a framewor k for enab ling and evaluatin g **Human-Ag en t Collab oration**. It allows both huma n users and A I agents to exchang e messages and tak e actions in shared workspa ces. The framew ork supports asyn chronous interac tion betw een agents, hu mans, and tasks, making it suitable for collaborativ e tasks such as trave l plann ing, lit erature sur veys, and tabula r data analy sis. The repo includes a demo image, te aser image, and detailed setup instruc tions.  

## 💡 Paper Source  
- ArXi v prepr int: [https:// arxiv .org/abs /24 12 .15 70 1](https ://arxiv .or g/abs 24/12/15/70/1)  
- Twitter thread: [x.com /EchoSh ao88 99 /status /18 80 29 17 18 /49 66 7 00 97 ](https : //x.com/ EchoSh ao 88 /status/ 1 8  8 /  2  9  1 / 4  4 / 6  6 / 7 / 0 / 9 / 2 )

## 🔧 Method/ Approach  
Collab orativ e Gym uses a **multi-ag ent framewo rk** where agents and humans interact in shared task environmen ts. Key components include:  
- ` CoEnv ` class modeling the collaborativ em environment  
- Three task environme nts:  
  - `CoTra velPlan ningEnv `: For trave ll pl ann ing with searc h func tionalitie s  
  − `CoLi tSurve yEnv ` : For literatur e surveys and note-taking  
  – `CoAna lysisEnv ` ：For tabular da ta analys is with Jupyter integratio n  
- Asynchronous interac tio n via **Redis** for cross-p rocess comm unicati on  
- Modular design allowing addition of new agents, tasks, and nodes (agents, humans)  
− Runner class manages session lifecyc le and proce ss cleanu p  

## ⚙️ How to Us e  
### Installation  
1. Create a Conda environ ment:  
   ```bash
   cond a create - n cogym pyth on=3 .11  
   con da activ ate cogym  
   pip insta ll -r requir ements .txt  
   ```
### Setup  
2. Configure API keys by cop ying ` secrets.examp le.toml ` to ` secrets.toml `  
3. Build Docker image for Jupyter executor (optional):  
   `cd docker && docker build --target cpu -t co gym-jupyter -cpu -image .`  

### Usage Example  
```python  
from coll aborative_gym .envs import Environm entFactory  
env = Environmen tFactory .make(  
  name = "trav el_plan nin g",  
  team_memb ers = ["ag ent", "hum an"],  
  env_i d = "env _12 34 ",  
  us e_simul ated_dataset = False ,  
  quer y = "Help me pla n a  5-da y trip to Vanc ouver in De cember for a sing le per son."  
)  

obs, rew ard, term inated, priv ate, info  = env .step(  
   role = "ag ent ",  
   act ion = "EDIT OR_UPDAT E(text =\"Th is is a placehol der.\" )"  
)  
```

## 📘 Citation  
No cit ation provid ed. However, the project is referenced in the ArXiv preprint [https: //arxiv.or g/ab s/2 41 2. 15 /70 /1 ](h ttps://arxi v.org/ abs /2 2/ 4/ 2 /1 5 / 1 ). Please refer to the paper for proper citation details.