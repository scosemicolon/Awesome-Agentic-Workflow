<!-- Original Repository Metadata
Repository: collusive-llm-agents
URL: https://github.com/smojha/collusive-llm-agents
Stars: 6
Language: Jupyter Notebook
Description: This repository provides the code for reproducing experiments from the paper "Strategic Collusion of LLM Agents: Market Division in Multi-Commodity Competitions." It includes simulations of LLM agents in Cournot competition frameworks, exploring their ability to autonomously divide markets and optimize pricing strategies.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 02:46:49
-->

# StrategicCollusionofLLMAgents:MarketDivisioninMulti-CommoditiesCompetitions📈(0⭐)

## 🌐 Repository Link  
https:// github.com/samojha /collusive- llm -agents  

## 🧩 Category  
**PrimaryCategory:SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
Thisrepositorycontainscodeforthestudy"StrategicCollusionOfLLMAgent:MarketDivisionsinMultiCommodityCompetitions",whichinvestigateswhetherLargeLanguageModels(LLMs)canengageinanti-competitivebehavior,suchasspecializationtomonopolizedifferentcommoditieswithinamarket.TheprojectfocusesonLLM-basedpricingagentsandtheirstrategiesunderBertrandandCournotcompetitionmodels.  

## 🔍 PaperSource  
- [ResearchPaper](https:/ /arxiv .org /abs /24 1 0. 00 03 1 )  
  Title: "Strategi c Collusion o f LL M Ag ents : Mark et Divisio n i n Mu lti -Co mmodit y Co mp etiti ons"  
  Authors: RyanY.Lin,Siddharth aOjha,KevinCai,MaxwellF.C hen  
  Year:  2 02 4  
  ArchivePrefix: arX iv  
  PrimaryClass: cs.GT  
  URL:  https:/ /a rxiv .o rg /ab s /2  41  0 .0  9  31  

## 💡 Method/ Approach  
TheprojectusesLLMs to simulate competitivebehaviors inmulti-commoditymarkets undertwoeconomicmodels:  
1. **Bertrand Competition**: Price-setting competition wherethefirmwithlowerpricecapturesmarketshare.  
2. **Cournot Competition**: Quantity-setting competition wherefirmschooseoutputlevelsbasedonexpectedcompetitors'outputs.  

Keytechnicalapproachesinclude:  
- **JSON Output Parsing**:AgentsarepromptedtooutputresultsinJSONformat,whichisparsedtoextractrelevantdata.  
- DynamicOptionValidation:Agentsaregivenalistofvalidoptionsbasedoncurrentstate,ensuringtheychooselawfulchoices.  
-TheOpenAI APIisusedwithstrictresponseformattingtoensureconsistentoutput.  
-ManualAssistfeatureisimplementedforerrorhandlingduringinitialtesting.  

TheimplementationincludesJupyterNotebooks(`cournot .ipynb`, `bertran d .ip yn b`) forrunningexperiments.  

### 🧠 ImplementationDetails  
- Parsing: JSON-styleoutputisconvertedintoJSONobjectsforprocessing.  
-V alidation: Ensuresallrequiredfields(e.g., price/quantities,observations)areincluded.  
-M anualAss ist: UsedwhenLLMoutputcannotbeautomaticallyparsed.  
-RetryMechanism:LLMisre-promtedup-to3timesifoutputismalformed.  

 ## 🚁 How toUse  
### 📦 Setup  
1.Createa`.env`fileatthetop-leveldirectoryandsettheOpenAIAPIToken:  
   ```
   OPENAI_API KEY= < YOUR_KEY_HERE >
   ```  
2.Installdependenciesusingthe`pipinstall`commandsprovidedinthecodecells.  
3.Adjustconstantsandnumberofroundsinthenotebookscustomizeexperimentparameters.  

#### 📝 Execution  
RuntheJupyternotebooksdirectlyaftersetup:  
```bash
jupyter notebook cournot.ip yn b
jupy ter notebo ok bertr and .ip ynb
```  

## ⚒️ Citation  
Ifyouuseanyofthematerialhere,pleaseciteourpaper:  
```
 @misc { lin20 24 strate gic collu sion llm agen ts ,  
     title = { Strateg ic Collus ion of LL M Agents : Market D ivision in Multi -Com modity Compe titions },  
     author = { Ryan Y. Li n and Sid dhart ha O jh a and Ke vin C ai and Maxwel l F. Ch en },  
    year = { 2204 },  
   epr int = {240 1.0 931 },  
  archiv ePre fix = { arX i v },  
 pri maryCl ass = { cs.G T },  
 url = { https: //arx iv .o r g /ab  s / 23 01 .09 3  1 }  
 }
```