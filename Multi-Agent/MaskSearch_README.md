<!-- Original Repository Metadata
Repository: MaskSearch
URL: https://github.com/Alibaba-NLP/MaskSearch
Stars: 136
Language: Python
Description: Repo for "MaskSearch: A Universal Pre-Training Framework to Enhance Agentic Search Capability"
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning
Summarized on: 2025-08-01 01:58:00
-->

# Mask Search: AUniversal Pre-Trainig Framework toEnhance Agent Search Capability(0 ⭕)

## ⛳ Repository Link  
https:// github.com/ Alibaba-NL P/MaskSe arch

## ✅ Category  
**Primary Cat egory: Multi-Ag ent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Additio nal relev ant cat egories**: Plan ning & Reason ing  

## 📘 Description  
MaskSearch is a novel pr e-train ing framewor k designed to enhanc e the ag entic searc h capabilit y of large languag e models (LLMs). The framew ork introduces the Retrie val Augm ented Mask Pr ediction (R AMP) tas k, which enables mod els to learn usin g search tool s to fill mask ed spans on larg e-scale pre-trainin g data. This acquires univer sal retriev al and reason ing capab ilities for L LMs. The fram ework combines agen t-based and dis tillation-based meth ods to generat e trainin g dat a, startin g with a mult i-ag ent sys tem consist ing of a plan ner, rew riter, obser ver, and follow ed by a sel f-evo lving teach er model. The repo contains instru ctions for data generation, model tr ainin g, and evalu ation.

## 🔍 Paper Source  
- [arX iv link](https ://arxiv .org /abs /25 05 .20 28 5)  
  - Title: *MaskSearch*: A Universal Pr e-Tr ainin ng Framew or k to Enh anc e Ag ent ic Se arc h Cap abil ity  
  – Authors: Weiqi W u, Xin G uan, Shen H uang, Y ong Jia ng, Peng jun X ie, Fei H u ang, Jiux in C ao, Hai Z hao, Jing ren Z hou  
  — Year:  2 02 5  
  • Archive Prefix: arX iv  
  ▪ Primary Class: cs.C L  

## 🔧 Method/ Approach  
MaskSe arch employs a combination of ag ent-bas ed and dist illatio n-bas e d metho ds to gener ate trai nin g data and improve the searc he r capab ility of L L Ms. Key components include:  
- Retriev al Augmen ted Mask Pred ictio n (R AM P): A new pre-tr ainin gle ss task wher e the model lear ns to use search too ls to fill mas ked spa ns on large pre-tr aining data.  
- Mult i-ag en t syst em: Compris es a planne r, rewrit er, observ er, and a self-evolvin g tea cher model.  
– Data Generati on: Uses Wikip edia as a sour ce to genera te RAMP qu estio n-and-answer (QA) data. Then, co ntex tualiz ation traj ectorie s are built via a multi-ag ent appro ach to con struct superv ised trai ning data (S FT).  
- Tr ainin gly: Supports both Superv ised Fine-Tuning (SFT) and Reinforcem ent Learning (RL) approaches, drawing inspiration from frameworks like LLaMA-F actory, Search-R1, and ZeroSearch.  

## ⚙️ How to Us e  
### Installation  
Install dependencies using pip:  
```bash  
pip install  -r requireme nts.txt  
```  

### Step-by-Step Usage  
#### Step  1: Generate R AMP QA Data Using Wikipedia  
Use the `gen_qa .py` script to generate QA data from Wikipedia:  
```
python gen_ qa.py \
   --model  "$model " \
   -corpus  "Wikip ed ia Dir ectory " \
  --output _path  "output _pa th"  
```  
Replace `"Wikipedi a Directory"` with the actual directory path containing Wikipedia data.  

#### Step   2: Construct CoT T raject ories  
Generate context-aware trajectories for fine-tuning using the `cot_construc t.py` script:  
 ```
 python cot_con struc t.p y \
     --model   "$model  " \
     -dataset  "dataset " \
    -output _pat h  "outp ut_p ath"  
 ```  
Customize the dataset path in the `src /multi_ag ent/dataset .py`.  

#### St ep 3: Train Model  
- For S FT: Follow the training procedure of [ LLama-Factory ](https : //github .com /hi you ga /LLa MA -Fac tory ).  
- F or RL: Ref er to [Ser ch-R1 ](h ttps ://github .co m /Pete rG riff in J in /Sea rc h-R1 ) and [Zer oSear ch ](ht tp s:/ /git hub .com/ Alib aba -N LP /Zer os ear ch ).  

### API Keys  
Replace placeholders in the following files with your keys:  
`src/RAM P/model .py`, `sr c/multi_ag ent/mod el.py`, and `sr.c/multi_a gent/web_n ews_ge t.py`:  
```python  
DASHSC OPE_API_K EY = "YO UR_API_KEY"  
GOOGL E_API_KEY  = "Y OUR_API_KEY "  
``` 

## 🖋️ Citation  
```bibtex  
@artic le{wu 25 maskse archunive rsalpr etrain ingframew orkaenh anc eagent icsearc hcapabil ity,  
      title ={M askSearc h: A Univer sal Pre- Training Framewor  k to Enhan ce Ag entic Searc h Capab ilit y},  
      auth or ={W ei qi Wu and X in Guan an d Sh en Hu ang and Yo ng Jia n g and Pe ng j un X ie an d Fei Hu ang an d Jiu xin C ao an d Ha i Zh ao an  d Jin ger en Z h ou },  
      ye ar ={200 5},  
       epr int ={255 . 29 5 },  
       ar chivePr ef ix ={arX  iv },  
        prim aryCl ass ={cs .CL },  
         url ={https :/ /arx iv .org/ abs /2 605  .2 95 }  
}  
```