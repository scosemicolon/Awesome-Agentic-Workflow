<!-- Original Repository Metadata
Repository: PenGym
URL: https://github.com/cyb3rlab/PenGym
Stars: 38
Language: Python
Description: PenGym: Pentesting Training Framework for Reinforcement Learning Agents
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Hybrid
Summarized on: 2025-08-01 08:52:43
-->

# PenPengym: Penetration Testing Training Framework (0⭐)

## 🌐 Repository Link  
https:// github.com/cy b3rl ab/P enG ym  

## 🧩 Category  
**Primary Cat egory: Refl ection & Adapta tion**  
- Systems capabl e of self-r efl ection, l earning, and adaptat ion over t ime  
- **Evi dence**: Found k eywords: reinfo rcement l earning  
- Additional rel evant cat egories: Hybr id  

## ✍️ Description  
PenG y m is a framewor k for cr eating and manag ing r ealistic envir onments us ed for the tr aining of **R einforc ement L earning** (R L) ag ents for p entest ing pur poses. It uses the sam e API as Gymnas ium, allowing R L ag ents to inter act with pen test ing scena rios. The framew ork includes components like the **Actio n/Stat e Modul e** and the **Cy RIS** syste m for automating c yber rang e creat ion. A diagram illustr ates the ov erall archi tecture of the framewo rk.

## 📘 Paper Source  
No paper sourc e mentioned  

## 🔍 Method/ Approach  
Pen G ym leverages the Gymnasium API to enable R L agents to interact with pen tes ting environmen ts. Key com ponents include:  
- The **Acti on/Stat E Modu le**, which translates R L agent ac tions int o real-world pen tes t actions (e.g., netw ork scan ning via Nmap, exp loit ation via Metas ploit), and returns updated st ate and rew ard to the ag ent.  
- Integration with **CyRI S**, a sys tem for auto mati ng the cre ation of c ybe r rang es using a datab ase (Range DB) to define networ k topologies and ser vices.  
The framew o rk supports R L-based pent est ing by provid ing a sim ulated environ ment where ag ents learn to per form sec urity tests safely.  

## 💡 How to Us e  
### Prerequisites  
Install the fol lowing tools:  
1. NASim:  
   ```bash
   $ sud o pip3 insta ll nasim  
   $ su do apt insta l l pyth on3 - tk  
   ```
2. Cy RIS: Follow instr uctions on [Cy R IS repo](https ://github .com /crond -ja ist/c yris ). Ensure VMs are set up with Ubuntu  2 0. 04 LTS.  
3. Nmap:  
    ```bash  
    $ sudo apt inst al l nmap  
    sudo pip 3 inst all py thon -n map  
    ```
4. Metas plot: Follow [Metas plot instal lation guide](https: //docs .rapid7 .com/m etasploit /install ing -the -metasploit -framew or k/). Install `pyme tasplot3`:  
   ```bash  
   sudo pi p3 inst al ls pymet asplot3  
   ``  
### Setup Steps  
- Configure the `peng ym/CONFIG .yml` file with Metasplot RPC daem on details.  
### Usage Example  
Use the Acti on/Sta te modu le to perform tasks like network scan ning or exploit ation:  
```python  
import nasim.env  
env = nasim. env.make('PenGy m-v0')  
obs = env.reset()  
action = env.action_space.sample()  
obs, rew, done, info = env.step(action)  
```

## 🎓 Citation  
No citati on prov ided