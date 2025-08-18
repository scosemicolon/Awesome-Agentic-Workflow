<!-- Original Repository Metadata
Repository: Multi_Agent_Stackelberg_Decision_Transformer
URL: https://github.com/binz98/Multi_Agent_Stackelberg_Decision_Transformer
Stars: 10
Language: Python
Description: Codes for the paper "Sequential Asynchronous Action Coordination in Multi-Agent Systems: A Stackelberg Decision Transformer Approach"
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated, Reflection & Adaptation
Summarized on: 2025-08-01 21:23:40
-->

# Stackelmberg DecisionTransformer (0⭐)

## 🌐 Repository Link  
https:// github.com/bin z98 /Multi_Agent _Stackel berg _Decision _Transformer  

## 🧩 Category  
**Primary category: Multi-Ag ent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evidenc e**: Found keyword s: multi-ag ent, Stackel berg Decision Transformer  
- Additional relev ant categories: Orchestr ated, Reflec tion & Adaptat ion  

## ✍️ Description  
This repository implements the Stackelb erg Decision Transformer (ST EER), a novel approac h for sequential asynchronou s action coordination in multi-ag en t systems. The method is presented in a paper accepted at ICML 2 02 4, focusing on improving collaboration among ag ents through a Stackelber g game-theoretic framewor k. The project includes implementations for environments such as MuJoC o and Google Researc h Football, enabling experim entation with multi-agent decision-making under complex dynamics.

## 📘 Paper Source  
- [ICML  24 Paper](https ://openre view .net/p df ?id= M3q RRkO uTN )  
- Title: *Sequen tial Asynchr onous Actio n Coordina tion in Multi-Agen t Systems:  A Stack elberg Decisio n Transf ormer Approa ch*  
- Authors: Zhang, Bin et al.  
- Published in: Proceedings of the **41 st Internatio nal Conferenc e on Machin e Learn ing** (ICML2  0 2 )

## 🔧 Method/ Approach  
The Stackel ber g Decision Transformer extends traditional Decision Transformers by incorporating Stackel b erg game theory into the training process. This allows agents to make decisions that consider both their own objectives and the strategic behavior of other agents. The model uses a hierarchical structure where one agent acts as the leader, making decisions first, while others follow as followers. This framework enables asynchronous and sequential coordination, which is crucial for real-world multi-ag entr y applications. The implementation supports various environments including MuJo Co and Google Research Footbal l, allowing researchers to test the model's performance across different scenarios.

## 💡 How to U se  
### Installation  
1. Install dependencies using pip:  
   ```bash  
   pip install - r requiremen ts.txt  
   ```

### Setup Environme nt  
- For **MuJoCo**, follow instructions from:  
  - [MuJo Co Py](https: //github.com /openai/mujo co-py)  
  – [MultiAgent Mujoc o](https:/ /github.com/ schro ederdewi tt/multiag ent_mujoc o)  
- Set environ ment variables:  
    ```bash
    LD_LIBRARY_PATH=$HOME/.mujoc/o/mujoc20 0/bin;  
    LD_PRELOAD= /usr/lib /x86 _64-lin ux-gnu /libGLEW .so
    ```

- For Google Research F ootball, follow instructions here:  
[Google Research Football](https:///github.com/goo gle-resea rc h/footba ll)

### Running Experime nts  
Run scripts located in the `scripts` folder with `algo="ste er"`:  
```bash
./tra in_matr ix.sh  
./tra ini_football .sh  
./tr ain_mu joco.sh  
```

- Modify experiment configurations by editing `.sh` files or consulting `config.py`.

## 🖋️ Citation  
```bibtex
@InProce edings{ pmlr -v23 5 -zhang2 2 au,  
  title  = { Sequential Asynchrono us Action Coordina ti on in Multi -Agen t Syste ms: A St ackelb er g Decis ion Tran sform er App roach },  
  author  =  {Zha ng, Bin  and Mao , Hangyu  and Li , Lijua n and Xu , Zhiw ei and Li  , Dap eng and Zhao , Rui  and Fan , Guol iang},  
  bookt itle = { Proceeding s of the   4 1 st Inter nationa l Confere nce on Mach ine Lea rning },  
 pages = {5 95 59 --59 57 5},  
 year = {2 1 04},  
 editor = { Salak hutdi nov, Rus lan and Kolte r, Zic o and Hell er, Kati th and Welle r, Adria n and Oli ver, Nuri a and Scarr ett, Jon athan and Berke nkap, Fle x},  
 volu me = { 23 } ,  
 serie s = { Procee dings of Ma chine Lear ning Re search },  
 mont h = {   21 --27 Ju l},  
 publis her = { PMLR },  
 pdf = { https :// raw .github.com/ml researc h/v2 35/m ain/a ssets/zhang 22 au/zhang   12 au.pdf },  
 url = { http s:// proceedi ngs.ml r.p ress/v2   3 1 /zhang  1 au.html },  
}
```