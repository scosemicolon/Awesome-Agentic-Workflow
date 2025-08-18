<!-- Original Repository Metadata
Repository: MAS-GPT
URL: https://github.com/MASWorks/MAS-GPT
Stars: 45
Language: Python
Description: Official implementation of MAS-GPT: Training LLMs to Build LLM-based Multi-Agent Systems
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 07:48:15
-->

# [ ICML25 ] MAS-G PT: Training LLMs to Build LLMBased MultiAgent Systems ( 0 ⚠️ )

## 🔊 Repository Link  
https:// github.com / MASWorks / MAS-GT

## ✅ Category  
**Primary Catégorie: Planning et Réflexion**  
- Systèmes axés sur la planification, la réflexion et les capacités de décision logique  
- **Preuve**: Mots-clés trouvés : inférence  
- Catégories pertinentes supplémentaires : Multi-Agents, Réflexivité et Adaptation  

## 📘 Description  
MAS-GT est un modèle ouvert-source entraîné pour prendre une requête utilisateur et générer un système multi-agents complet, exécutable et adapté à la requête en une seule inférences. Ce système généré peut ensuite être utilisé immédiatement pour traiter la requete et fournir une solution de haute qualité. Le projet inclut des fonctionnalités clés comme la génération d'un MAS adaptatif aux requêtes, l'efficacité d'une seule inférance, et la sortie sous forme de code Python exécuable. Un diagramme visuel illustre le concept du système.

## 🧾 Paper Source  
[ ArXiv Preprint ](https:// arxiv.org / pdf / 25 03 0 36 86 )  
- Titre : MAS-GP T: Training LLCs to Buil LLC-Based Multi-Agent Sy stems  
- Auteurs : Ye, R ui, Tang, S huo, G e, R u i, D u, Y a xin, Y in, Z henfei, C hen, S iheng, S ha o, J ing  
- Journal : arX iv preprint, arXiV:2 50 2.0 98 66  
- Année : 2 02 4  

## 🔍 Méthode / Approche  
MAS- GP T utilise un modèle de langage de grande taille (LLM) pour générer automatiquement un système de multi-agence (MAS) complet et exécu table en réponse à une requète utilisateur. La méthode se base sur l'inférence directe pour créer un MAS personnalisé qui peut être exécuté comme un script Python. Le système permet également de déployer le modèle via des serveurs de LLM tels que vLL M ou SGL ang, offrant ainsi une flexibilité dans l'exécution. Les agents générés peuvent utiliser différents modèles pré-entraînés pour leur fonctionnement.

## ⚙️ Comment Utiliser  
### Étapes d'installation et de configuration  
1. Cloner le dépôt :
```bash
git clone git@github.com:MASWorks/M AS-GPT .git
cd MA S-GPT 
conda create -n masg pt py thon =3. 12 
conda acti vate masg p t 
pip install r -r requiremen ts.txt 
# Télécharger les poids du modèle depuis HuggingFace Hub : https:// huggingface .co / MASWork s / MAS -GPT -32 B
`` `
2. Préparer vos données de test dans `./tes t /data_poo l /{your_dataset_nam e}.json` avec le format suivant :
```json
{
    “query”: “…”, 
    “gt”: “…”，
    “tag”: [“…”],      // optionnel
    ”source”: “…”    // optionne l
}
``` 

3. Générer le MAS :
``` bash
# Option1 : Utiliser le LLM local
CUDA_VISIBLE_DEVICES= 0, 1 python m asgpt_m as_ gen.py \
–masg pt _nam e MAS-G P T-3 2B \ 
–mas gpt _m od el _pa th {your downlo aded mo del pa th } \ 
—test_dataset_n ames MATH GS M-H ard \ 
-gpu_num  2 

# Option2 : Utilisez le L LM déployé (ex. déployez le modèle avec vLL m, S GLang )
python masgp t_ma s_g en.py \
—masg p_t _na me MAS-G-P T- 32  B \ 
——masg_pt_s erving_u rl {your ser ved LLM ur l } \  
—max_workers  {set selon votre mémoire GPU } \   
—test_data_set_names M ATH GS M- Hard
`` `

4. Exécuter le MAS généré :
- Mettez les informations du modèle (utilisé pour piloter l’agent, par exemple, llama- 70 b-instruc t) dans ` ./model_configs /model_config.json ` :
``` json
{
   "model_d ict": {
       "llam a-3 -70  b-in struc t": [
           ["llam  a-  3-  b- inst ruct ", "http: // aa.bb.c c.dd : port /v1",  "EMPTY"] 
       ]
   }, 
   "wor ker_dict": { 
       "l lam a-   3 - 7 0b - instr uc t":  4 0 
   }
}
``` 
- Exé cuter le MA S généré avec :
``` shell
python mas gp t_ma  s_i nfer.py \ 
--mas_mod el_name {nom du modèle utilis é pour pilot er l’ag ent, par exem ple, llam a -3 - b -instruc t } \     
--mas g pt _n ame MAS-G  P T -3  1B \  
--test_data set_names M AT H GSM -Hard
`` 

5. Évaluer les performances  
À jour...

## 🗂️ Citation  
``` bibtex
@article { ye20  5mas , 
title = {MAS-GP  T: Tr ainin g LLM s to buil d LLM -based mu lt i-age nt sys tems }, 
author = {Ye, Ru i and Tan g, Shu o and Ge , Rui an d Du, Ya xin an d Yin, Zh enf ei an d Chen, Si heng an d Shao , Jing }, 
journal = {arX iv pr epr int arX  iv:2   5  0   2 .0 8  6  8}, 
year = {20   }
`` `