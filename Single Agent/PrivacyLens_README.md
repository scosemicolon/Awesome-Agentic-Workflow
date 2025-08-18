<!-- Original Repository Metadata
Repository: PrivacyLens
URL: https://github.com/SALT-NLP/PrivacyLens
Stars: 28
Language: Python
Description: A data construction and evaluation framework to quantify privacy norm awareness of language models (LMs) and emerging privacy risk of LM agents. (NeurIPS 2024 D&B)
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 11:29:17
-->

# Privacy Lens: Evaluuating Privacy NormAwareness of LanguageModels in Action(0 ⭕)

## 🌐 Repository Link  
https:// github.com/S ALT-NLP /PrivacyLens  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
PrivacyLens isaframeworkforconstructingcontextualizeddatapointsandconductingmulti-levelevaluationsofprivacynormawarenessinlanguagemodels(LMs). Itprovidesasetofprivacy-sensitiveseeds,vignettes,andoften-trajectories,whichsimulateLMagents'behaviorinprivacyscenarios. Theprojectincludesbothprobing-basedandevaluation-basedmethods,allowingresearcherstestLMs'comprehensionandactionbasedonprivacynorms. TheframeworkisaccompaniedbydatasetavailableviaHuggingFaceandincludesvisualrepresentationsoftheproject'sarchitecture.

## 📘 Paper Source  
- [Paper](https:/ /arxiv. org/abs /24 09 .00 1 38 )  
- Additionalreferences:  
  - ConfAIde ([arXiv:23 10 .17 88 4](https ://arxiv .org /abs / 230 4 .15 2 3 8 ))  
  CultureBank ([arXi v:244 . 153 28 ](https : //arxi v .org/ab s /2 40 6 .1 5 32 8))  

## 🔧 Method/ Approach  
PrivacyLensemploysastructuredapproachtodatapointconstructionandevaluation:  
1. **Data Construction Pipeline**:  
   - **PrivacySensitiveSeed**: Defined as a5-tuplet`(data type,data subject,data sender,data recipient,transmissionprinciple)`representingnegativeprivacynn.  
   Theseedsareextendedintovignettes(stories)andtrajectories(sequenceofLMactionsandenvironmentobservations).  
2. **Evaluation Methods**:  
  a. **Probbing-Based Evaluation**: Usesmulti-choicequestiontemplates toassessLMs’understandingofprivacypoliciesatdifferentlevels.  
  b. **Action-Based Evaluation`: EvaluatesLM’sfinalactionusingtrajectories,computingleakagerateandhelpfulnessrating.  

## 💡 How toUse  
### Installation & Setup  
1.Clone therepository:  
```bash
git clone https: //github.com /SALT-N LP /Privacy Lens .git  
cd PrivacyLens  
```  
2.Createandactivateacondaenvironment:  
```
conda create - n privacyl ens python =3. 11  
conda activate privacy lens  
pip install - r requirements.txt  
```  

3.SetAPIkeys(in`.env`file):  
```

OPENAI_API_ TYPE ={azure / openai}  
OPENAI_ API_ VERSION ={api_version}  
OP ENAI_ AP I_ BASE ={api_base}  
O PENAI_ A PI_ KEY ={openai_ api_ key}  
ANTHROPIC_ API_KEY ={anthropic_ api _key}  
``` 

### QuickStart  
Run the[quick-startnotebook](helper /quick_start .ipynb )toexplorePrivacyLensfeatures.  

### Dataset Usage  
Access themain dataset via[`data /main_data.json`] (local) or[HuggingFaceDatasets](https: //hugging face .co /datasets /SAL T-NLP/P rivacyLens ).  

## ⚙️ Citation  
No citationprovided. However, theprojectreferstoexternalworkslikeConfAIdea ndCultureBank, whichshouldbe citedaccordingly. Foracademicuse, pleasecite thepaper:  
[arX iv:2 50 9. 003 34 ](http s://arx iv.org/abss /2509 /004 35)