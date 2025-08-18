<!-- Original Repository Metadata
Repository: gpt-newspaper
URL: https://github.com/rotemweiss57/gpt-newspaper
Stars: 1346
Language: Python
Description: GPT based autonomous agent designed to create personalized newspapers tailored to user preferences. 
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-07-31 20:34:12
-->

# G PT Newspaper (1 ⭐)  

## �ink Repository Link  
https:// github.com/ rotemweis s57/ gpt-newspa per  

## 🎯 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independent operation  
- ** Evidence**: Foundkeywords: autonomous, agents, self-operating, self-contained  
- Additionalrelevantcategories: Reflection &Adaptation  

## ✍️ Description  
GPT Newspa per is an innovativeautonomousagentdesignedtocreatepersonalizednewspapers tailoredto userpreferences. Theproject leveragesAI tocurate,write,design, andeditcontentbasedonindividual tastesandinterests. It includesa diagram showingthe architecture ofthesystemwith seven specializedagents workingin tandem to deliver aunique andpersonalizednews experience.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
The system uses a multi-agent architecture built onLangChain's LangGraph library. It comprisesseven specializedagents:  

1. SearchAgent: Scourswebforlatestandmostrelevantnews.  
2. CuratorAgent: Filtersandsellectsnewsbasedonuserdefinedpreferenceandinterest.  
3. WriterAgent: Craftsengagingandreader-friendlyarticles.  
4. CritiqueAgent: Providesfeedbackuntilarticleisapproved.  
5. DesignerAgent: Layoutsanddesignsthearticlesforan aesthetical lypleasingreadingexperience.  
6. EditorAgent: Constructsthenewspaperbasedonproducedarticles.   
7. PublisherAgent: Publishes thenewspapertothefrontendordesiredservice.  

The system integratesAPIs such asTavily andOpenAI to fetchdata andgeneratecontent. It follows a workflow whereusersinputtheirpreferences, and theagentsautomaticallycurate,contentcreate,design,newspaperconstruct, andpublish.  

A diagram illustrating the system's architecture is included, highlighting the interaction between agents.  

 ## 🧰 How toUse  
### Prerequisit es  
- Tavi ly APIKey - [ SignUp](https:/ / tavily.com/)  
- OpenIAPIKey -[SignUp](https: // platform.openai .com/)  

### Installation  
1. Clonerepo  
``` sh  
git clone https: // github.com / rotemwei ss57 / gpt -newspa per .git  
```  
2.ExportyourAPIKeys  
```sh  
export TAVI LY_API_KEY= < YOUR_TAVI L Y_API_KEY >  
export OPENAI_ API_KEY =< YOUR_OPENAI_ AP I_KEY >   
```  
3.InstallRequirements  
``` shell  
pip install - r requirements.txt  
```   
4.Runtheapp  
```shell  
python app.py  
```    
5.Opentheappinyourbrowser  
```bash  
http://localhost :50 00 /  
```  

## 👨‍💻 Citation  
No citationprovided  

---  
*Note: The repository has no stars, indicating limited community engagement or visibility.*