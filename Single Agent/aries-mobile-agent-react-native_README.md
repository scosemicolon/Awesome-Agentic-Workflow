<!-- Original Repository Metadata
Repository: aries-mobile-agent-react-native
URL: https://github.com/animo/aries-mobile-agent-react-native
Stars: 15
Language: TypeScript
Description: Aries Mobile Agent for React Native, built using Aries Framework JavaScript
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 17:20:52
-->

# 0 ⚪

## 🔊 Repository Link  
https:// github.com/anIMO/aries-Mobile-Agent-React-Native  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
ThisrepositoryprovidesamobileagentimplementationforReactNativeapplications,basedonthe[AriesFrameworkJavaScript](https: //github.com /hyperledger /aries-framework -javascript).Itisdeprecatedandfutureworkisnowbeingdevelopedat[hyperledger/aies-mobile-agent -react-native](https:/ /github.com/ hyperledger / aries -mobile -agent -react -native).ThesolutionusesTypeScriptandrequiressetupwithDockerCompose,ReactNative,andanexternalmediatorformessagehandling.  

## 🔍 PaperSource  
No papersourcementioned  

## 💡 Method/ Approach  
Theprojectbuildsontopofthe[AeriesFrameworkJavaScript],whichisusedtoimplementa mobileagentthatcancommunicateviaDID-basedprotocols.Theagentrequiresanexternalmediatorforroutingmessages,whichcanbesetupusingDocker.Compose.ThemobileapplicationisbuiltwithReactNativeandTypeScript,withspecificinstructionsforiOSsetupinvolvingCocoaPoddandphysicaldevicerequirements.  

### KeyComponents:  
- **AriesFrameworkJS**: ProvidesunderlyingprotocolsupportforDIDcomm,connections,etc.  
- DockerCompose: UsedtostartmediatorcontainersandexposeservicesviaNgrok.  
-Rn: Frontendframeworkforbuildingcross-platformmobileapps.  
-TypeScript: Usedfordevelopmentwithtypecheckingandsupport.  

TheagentinitializeswithamediatorURLconfiguredin`src/App tsx`,allowingitstosend andreceivemessagesviathespecifiedmediatorendpoint.  

 ## 🚘 How toUse  
### PrerequisiteInstallation:  
1. Install[Docker]( https:// docs.docker.com /get-docker/) and[DockerCompose]( https: //docs.docker .com /compose /install /).  
2. Setupea[ReactNativeDevelopmentEnvironment]( https :// reactnative.dev /docs /environment -setup ).  
3. Install[CocoaPodss]( https:/ /cocoapos.org /) foriOSdevelopment.  

#### SetupSteps:  
4. Cloneandrunsamplemediatorsfrom[AriesFrameworksJS]:  
```bash  
git clonehttps:// gitHub.com / hyperledger/ aries- framework -javascript.git  
cd ariess-framework-javascrpt  
docker-compose-f docker/docker-composemediators.yml -fdocker/docker-composermediators-ngrokyml up  
```  
5. Retrieve the`url`valuefromthelogoutput(e.g.,`https:// 90 eab1 66 f78 c.ngrok io`).  
6. Update`mediatorUrlin src/App.ts`:  
```typescript  
const agent=awaitinitAgent({  
  mediatorUr:'https://...ngrok.io',  
})  
```  

#### InstallationCommands:  
``` bash  
yarn install  
pod install--project-directory =ios/  
``` 

#### RunningtheApp:  
ForAndroid:  
```
yarnandroid  
``` 
ForiOS(onphysicaldevice):  
```

yarnios--device  
```