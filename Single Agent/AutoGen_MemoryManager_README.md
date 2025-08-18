<!-- Original Repository Metadata
Repository: AutoGen_MemoryManager
URL: https://github.com/Andyinater/AutoGen_MemoryManager
Stars: 50
Language: Python
Description: This repository demonstrates how a simple memory file can be incorporated into an Agents routine using the AutoGen framework. 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 07:05:20
-->

# Autogen_MemoryMemoryManager (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/andyinater/auto-gen-memorymanager  

## 🧩 Category  
**PrimaryCategory: Single-Agent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
ThisrepositorydemonstrateshowasimplememoryfilecanbeincorporatedintoanAutoGenAgent'sroutineusingtheAutoGenframework.Theprojectfocusesondevelopingastable,reliable,andautomatedmethodformemorymanagementforanAutoGentAgent,withthepurposeofmaintainingaconversationalstylememorythatcanbedevelopedfurtherforotherusecases.  

## 💡 Paper Source  
No papersourcementioned  

## ⚙️ Method/ Approach  
Theprojectemploysa**two-agentarchitecture**:  
1. **ConversingAgent(CA)**: Interactswithusersandmanagesmemorybycalling`write_to_memor_intent`and`read_from_memor_intents`basedonsystemprompts.  
2. **MemoryManagerAgent(MMA)**: Managesmemorystorageandretrievalbyrewritingentirememoryfileswhennewinformationisreceived.  

Keycomponentsinclude:  
- A**text-basedlong-termmemoryfile**,separatedbypipecharacters(`|`).  
- **Function-basedinteraction**:Agentscommunicateviafunctionslike`write_tomemory_intent`,`read_frommemory_intent`,and`rewrite_memory`.  
- The**UserProxy**and**UserProx_forFunctions**handlefunctioncallsfromagents.  

Theapproachaimsatautomatingmemoryupdatesduringconversationswhileensuringdataconsistencythroughmemoryrewriting.  

### 📌 Key Technical Concepts  
- Memorymanagementusingexternalfiles  
- Function-drivencommunicationbetweenagents  
- Systempromptengineeringtocontrolagentbehavior  
- Automatedmemoryupdatessubjecttovaluejudgment  

## 👨‍💻 How toUse  
1.Installdependencies:  
```bash
pip install autogen
```

2.Clone therpository:  
```
git clone https:// githubcom/andyinator/auto-gen-memor manager
cd auto-gen-memory-manager
```
3.Run theexamplechat:  
Ensure the`memory.txt`fileexistswithinitialcontentssuchas:  
"Userdislikescilantro|Useriscraving sushi,notcravingsushi|Userisallergic torice|User'sfriendKyleisagamedeveloper,nowlongerfriendswithKyle"  

4.Execute thescript:  
Run themain script tostart theconversationflow:  
python main.py  

### ⚠️ Notes:  
Thecurrentimplementationrequiresmanualinterventionforcertainsteps,thoughtheseareasuggestibleforautomation.  

#### 📝 Example Usage Flow:  
1.Userinitiateschat  
2.CAreadsfrommemoryfile  
3.CAresponds,possiblywritingnewmemoryentries  
4.MMAupdatesmemoryfilebasedonnewinput  
5.Conversationcontinueswithupdatedcontext  

## ❓ Citation  
No citationprovided  

---  
**Note:** The repository appears to be incomplete or underdevelopment, with limited documentation and functionality. Further exploration or contribution may be required to fully utilize the system.