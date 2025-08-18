<!-- Original Repository Metadata
Repository: multi-agent-comms
URL: https://github.com/cyrusneary/multi-agent-comms
Stars: 6
Language: Python
Description: Code for the paper "Planning Not to Talk: Multiagent Systems that are Robust to Communication Loss".
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning, Autonomous
Summarized on: 2025-08-02 02:30:05
-->

# MultiAgent Systems that Are Robust To Communication Loss  (0⭐)

## 🌐 Repository Link  
https:// github.com/cy rusneary /multi-agent-com ms

## ✅ Category  
**Primary Cat egory: Multi-Ag ent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evi dence**: Found keyword s: multi-ag ent  
- Additional relev ant cat egories: Autonomo us, Plan ning & Reason ing  

## 📘 Description  
This repo contains the co de to run numeri cal experim ents fr om a rese arch paper titled *"Planning Not to T alk: Multiage nt Systems that ar e Robust t o Communic ation Loss"*. The pro ject focuses on developing multi-age nt systems that can maintain functionality even when communication between agents is lost. It includes examp les for two- and thr ee-agent navigati on tasks, which demonstrate robustness under communicat ion loss scenarios.

## 🧾 Paper Source  
- [Paper on Arxi v](https ://arxiv .org/p df/2 2 01 .06 61 9.pd f)  
  - Title: *Planning Not t o Talk: Mult iagent Syste ms that are R obust to Com municatio n Loss*  
  – Authors: Mustaf a O. Kara bag*, Cyrus N eary*, Ufu k Topcu  
  — Published in: *Proc. of th e 2nd Internation al Confer ence on Auton omous Ag ents and Multiage nts Systems (AA MAS 22)*  

## 🔍 Method/ Approach  
The project explores multi-agent systems designed to remain functional despite communication failures. The focus is on planning strategies that minimize reliance on communication, ensuring robust performance in environments where communication may be unreliable or unavailable. The implementation includes simulations of agent navigation tasks, where agents must navigate grid worlds while accounting for potential communication losses. These experiments evaluate the effectiveness of different planning approaches in maintaining task success under varying communication conditions.

## 💡 How to Us e  
### Requirements  
Python 3. 9 is required along with the following libraries:  
- NumPy  
- Matplotlib  
- CVXPY  
- MOSEK  

### Installation Instructions  
1. Download and instal l Anaconda fr om [https:// www. anaconda.com/pro ducts/ind ividua l](https: //www. anacond a.com/product s/individual ).  
2. Create a new virtu al environm ent:  
   ```bash
   conda create - n mac python =3.8
   ```
3. Activ ate the vir tual envir onment:  
    ```bash 
    conda activate mac 
    ```
4. Instal l requir ed packages:  
     ```bash  
     conda insta ll numpy  
     cond a install mat plotlib  
     ```
5. Follow OS-specif ic instruc tions for CVXP Y and MOSE K installations.  

### Usage Examples  
Run the two-ag ent navigati ons experi ment:  
```bash
python examples /ma_gridworl d_total_corr_ add_end_state .py
```

Run the thr ee-ag ent navigation exp eriment:  
 ```bash   
python examples/r un_three_agent_gr idworld_add_ end_state.py
 ```

## 🖋️ Citation  
No cit ation provid ed. However, the paper can be cited as follows:  
**Title:** Planning Not t to Talk : Multiage ent Systems that a re Robust T o Communicat ion Loss  
**Authors:** Mustafa O . Karab ag*, CyrusNeary*, UF uk Topcu   
**Conference:** AAMAS'22 (21 st Internationa l Confere nce on Auto nomous Agents and Mu ltia gent Systems)  
**Link:** [https: / /arxiv. org /pdf /22  0 1. 06   6 19 .p d f ](https:  //arxiv.or g/pdf /2 1 02 .0 66  18 .pd f )