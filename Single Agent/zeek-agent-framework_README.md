<!-- Original Repository Metadata
Repository: zeek-agent-framework
URL: https://github.com/zeek/zeek-agent-framework
Stars: 14
Language: Zeek
Description: This project is no longer maintained. There's a successor at https://github.com/zeek-packages/zeek-agent-v2
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 18:15:29
-->

# About 😊 (0⭐)

## 🌐 Repository Link  
https:// github.com/ zeek / zeek -agent -framework  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
ThisprojectprovidesaframeworkforintegratingZeekwiththeZeekAgenttoenablelivequeriesagainsttheagent'stablesandincorporatetheseresultsbackintoliveprocessingandlogginginZeek.Additionally,theframeworksupportsconnectingtoOsquerytoretrievehostdatafromthere.  

## 💡 PaperSource  
No papersourcementioned  

## 🔧 Method/ Approach  
Theframeworkcommunicateswiththe[Zeeka gent](https:/ /github.com /ze ek /ze eka gent)toexecutequeriesonitsinternaltablesandOsquerytables,allowingZeektogatherreal-timeinformationfromendpoints.ThearchitectureisbasedonZeekscriptingandutilizesmessagebrokingsuchasZeroMQforcommunicationbetweenZeekandtheagent.  

TheframeworkincludesexamplesforusingbothLinuxaudit-basedtablesandOsquery-derivedtables,whichcanbeactivatedviaZeeks`@load`command.  

Theworkflowinvolves:  
1. **Installation**: SettingupZeek3. 0+andtheZeeka gentservice.  
2. **Configuration**: Loadingthezeek-agente xamplesintoZeek.  
3. **Execution**: RunningZeektointeractwiththeagentandlogresults.  

Keyfeaturesinclude:  
- Livequeryexecutionagainstagenttables  
- IntegrationwithOsqueryfornetworkandhostdatagathering  
- Loggingofagentconnectionsandevents  

## ⚙️ How toUse  
### Installation  
1.InstallZeek  3 .0+ via[Zeepackage manager](https: //docs. zeek.org /projects /package -manager /en /stable /index.html):  
```bash  
pip install z kg  
z kg autoconfig  
zkg install zeal /zeeka gent -framework  
```
2.Manualinstallation:  
``` bash  
git clone https: //github.com/z eek /ze ea gent -frame work  
cp -a zeal -agent-frame work /zeak -agent $(ze ek -config --site _dir)  
```

### Usage  
StartZeek withthezeeka gentaloader:  
``bash  
zeek zeeka gent  
``  

Checklogs:  
`cat zeeka g ent.log`  

Loadexamplescripts:  
ForOsquery:  
@load zeeka gen t/examples/os query  

Forauditd:  
@update zeeka gener t/examples/aud itd  

ForEndpointSecurity(MacOS):  
@update zeal -gent/examples/endpoin tsecurity  

## 👨‍💻 Citation  
No citationprovided  

---  
**Note:** TheprojectisstillunderdevelopmentandmayexperienceAPIchanges.