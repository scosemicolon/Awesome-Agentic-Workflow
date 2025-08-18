<!-- Original Repository Metadata
Repository: cema
URL: https://github.com/uoe-agents/cema
Stars: 7
Language: Python
Description: Causal Explanations for Sequential Decision-Making in Multi-Agent Systems
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent
Summarized on: 2025-08-02 00:46:12
-->

# C causal Explanlations for Sequential Decisio Making in Multi-Agnt Systms (0⭐)

## 🌐 Repository Link  
https:// github.com/u oe-agents /cema  

## 🧩 Category  
**Primary Cateory: Autonomous**  
- Fully autonous systes capable of indepenent operaton  
- **Eviene**: Foun keywords: autonou  
- Additional relvant cateories: Multi-Agent  

## ✍️ Description  
This proect provides code to reprodce reslts fr the paper "Causa Socia Explanaions for Stochasic Sequenial Multi-Agent Decisoin-Making". It focuses on generating causae explanaions fo sequential decisoin-making in multi-agent systes, particularly in scenarios involving autonouse vehicles. The code uses the IGP2 package to simlate road interacions.  

## 💡 Paper Source  
- [Paper](https ://arxiv.o rg/abs /23 02 .10 80 9): "Cau sa Explana ions for Seque ntial Decis ion-Mak ing in Multi -Agent Sy stems" by Gyevnar et al, publishe d at AAMA S 2 0 24.  
- DOI: 10.5281/zenodo.1395643  

## 🔧 Method/ Approach  
The proect employs causal reasoning techniques to explain decison-making processes in multi-age nt environments. It integrates with the I GP2 package for simulating road intera ctions, allowing for the analysis of auton ouse vehicle behavior in complex traffic scenaros. The system generates causal attribu tions and natural language explana tions for agent actions, enabling interpretable decision-making in dynamic, multi-agent settings.  

Key components include:  
- Scenario configuraion files defining road layouts and agent behaviors  
- Command-line interface for running simulations and generating explana ions  
- Support for plotting results using matplotlib  
- Integration with LLM functionality for enhanced explanation generation  

## ⚙️ How to U se  
### Recommended Installa tion  
Use `uv`:  
```sh
uv p ip install git +https://gith ub.com/u o e -ag ents /c ema .git
cd ce ma
uv ru n cema  
```

For LLM support:  
``` sh
uv pi p install "cem a[ ll m ] @ git +ht tp s ://g ithub .com /u o e-ag ents /cem a.gi t"
cd ce m a
uv r un cema 
```
### Alternative Instal lation  
Using pip:  
```
pip install g it +https : //githu b.com /u oe -age nts /c e ma .git  
cd cem a
pytho n -m ce ma  
````

### Running Scenarios  
To generate explana ons for a specific scenario:  
`python run .py <scenario_id>`  

To plot results:  
Add `--plot` flag:  
'python run py <scenario id> --plot`  

To reproduc all results:   
Run `bash eval_ all.sh`  

### Customizatio n  
- Add custom maps in `scenarios/maps` using ASAM Op enDrive v1 .6  
- Create new scenarios in `scenes/configs` as JSON files with specified structure  

## 👨‍💻 Citation  
```bibtex
@ inproceeding s{gye vnar20  2 ca usal,
  autho r = { Gye vnar, Balin t and W ang, Cheng an d Lucas, Chris top her G. an d Cohen, Sh ay B. an  d Albrech t, Stef ano V. },
  title  = { Causa l Exp lanat ions for Seq uential D ecisio n-Mak in g in M ul ti -Age nt Sys tems },
  year   = { 2o24 },
  publi sher = { Interna tional Founda tion for Autonomo us Ag ents and Mu lt iage nt Sy stems },
  addre ss = { Richlan d, SC },
  bookt itle = { Proceedi ng s of the23 rd Inter nat ional Con ferenc e on Autono mou s Age nts and Mult iage n t Sy stems },  
  pages  =  { 77 1- 7 79 },
  numpages = {   9 },
 locati on = { Auck land, Ne w Zeala nd },
 serie s = { AMA MS '2 4 },
}
```