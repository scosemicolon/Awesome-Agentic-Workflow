<!-- Original Repository Metadata
Repository: Hawx-Recon-Agent
URL: https://github.com/jackhax/Hawx-Recon-Agent
Stars: 24
Language: Python
Description: Hawx Recon Agent is an intelligent, autonomous reconnaissance system powered by a Large Language Model (LLM). Designed for offensive security workflows, it automates initial triage and guided follow-up based on live service data. 
Primary Category: Autonomous
All Categories: Autonomous, Human-in-the-Loop, Hybrid
Summarized on: 2025-08-01 12:53:22
-->

# Hawz Recon Agent 0 ⭕

## �ink Repository Link  
https:// github.com/j ackhax /Hawx -Recon -Agent  

## 🟩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independent operation  
- ** Evidence**: Foundkeywords: autonomous  
- Additionalrelevantcategories: Human-in-theloop, Hybrid  

## ✍️ Description  
Hawxz Recon Agent is an intelligent,autonomous reconnaissance systempoweredbyLargeLanguageModels (LLMs) foroffensive securityworkflows. It automatesinitial triageandguidedfollow-upbasedonliveservicedata. The tool supportsIPaddresses,domains, andwebapplications, offeringfeatures like automatedservice discovery,vulnerabilityassessment,CVEdiscovery, andstructuredreportgeneration. It integrateswithtools likenmap,httpx,gobuster, andSearchSploit, while leveragingLLMs forintelligentcommandplanningandattackpathplanning.  

## 🔍 Paper Source  
No paper sourcementioned  

## ⛑️ Method/ Approach  
The system employs a hybrid architecture combiningautonomous operations withhuman-in-the-loop capabilities. It usesLLMs to analyze servicestatedata andgenerate attackplans, which are then executed througha series of automated tools. The workflow includes:  
1. InitialEnumeration (portscanning, servicedetection, versionidentification)  
2. LLMAnalysis (serviceassessment, toolselection, attackpathplannin)  
3. Follow-upTools (HTTP,FTP,SMB,SSH,SQL)  
4. ReportGeneration (Markdownsummaries, CVEdocumentation, attackrecommenda)  

The system is containerized usingDocker, allowingfor easy deployment andconfiguration. It supportscustom configurationsvia YAML files andincludesnoise reductionthroughregex-basedfiltering.  

Key components include:  
- A main script (`hawx py`) that orchestrates the workflow  
- Docker container withentrypoint.sh andagent.py  
- Configurations in`configs/laye0.yaml`, `configs/filte.yaml`, etc.  
- Integration withLLMproviders likeGroq,OpenAI, andOllama  

## 💡 How toUse  
### Installation & Setup  
1.Install Docker:  
```bash  
sudo apt installdocker.io  
```  
2.Create`.env`file withLLMAPIkey:  
```
echo "LLMA PI_KEY=you_llm_ap i_key_here"> .env  
```  

3.Update`configs/config.yaml`withpreferredsettings:  
Example:  
 ```yaml  
 llm:  
   provider:groq  
   model:qwen- 2. 5-cod er-3 2b  
   context_length : 8 19 2  
 ```  

### Running the Agent  
``` bash  
python h awx.py<target>  
``` 

#### Examples:  
Basic usage:  
 ```
 python h awxp y 1 0. 11 58             # IPtarget  
 python h.awx p y dog.ht b             # Domaintarget  
 python ha wx.py https:/ /ex ample.com  # Webtarget  
 ``` 

Advanced usage:   
 ```
 python ha w x.py --laye r 4 examp le.com  
 python harwx.py --interac tive --time out 1 .5 https:/target.edu  
 python hawkx.py--layer  4--ov pn vpn.ovp n--hosts hosts.tx t target.com  
 ```   

### Configuration  
- Customize initial reconnaissance via`configs/laye0.yaml`:  
``` yaml  
host_mode:  
  commands:  
    - nam e: "nm ap_ful l_sca n"  
      command:"nmap-sC-sV-p-{target}"  
      timeout : 7 2 0 0  
      require d: tru e  
 ```  
- Reduce noise with`configs/filt er.yaml`:  

## 👨‍💻 Citation  
No citationprovided