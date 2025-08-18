<!-- Original Repository Metadata
Repository: anyi
URL: https://github.com/jieliu2000/anyi
Stars: 29
Language: Go
Description: A Golang autonomous AI agent framework for assisting real work
Primary Category: Autonomous
All Categories: Autonomous, Tool Integration
Summarized on: 2025-08-01 11:03:48
-->

# Anyي - OpenSource Autonomous AIAgent Framework (1⭐)

## 🌐 Repository Link  
https://www.github.com/jie-liu21/any-i

## 💡 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomoussystems capable ofindependentoperation  
- ** Evidence:**Foundkeywords: autonomous  
- Additionalrelevantcategories: ToolIntegration  

## 📘 Description  
Anyi isa powerfulautonomousAIagentframeworkthat helpsyoubuildAIsolutions thatseamlesslyintegratewithreal-worldworkflows throughunifiedLLMinterfaces,robustvalidationmechanisms, andflexibleworkflowsystems. Theprojectsupportsmultimodalsupport,configdrivendevelopment, andintegrationwithmultipleLLMproviders.

## 🧾 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
Anyis designed as a modular and extensible framework for building autonomous AI agents. It provides:  
- A universal interface for connecting to various Large Language Models (LLMs), including OpenAI, Azure OpenAI , Anthropic , ZhipuAI, Alibaba Cloud Lingj i, Ollam a, DeepSeek, and SiliconCloud.  
- An extensible workflow system that allows chaining of steps with validation, retries, and dynamic prompt generation using Go templates.  
The framework emphasizes flexibility by supporting both code-based and configuration-driven (YAM L, JSON) definitions of workflows and LLMclients.  
It also includes features like mult imodal support (text + image input) and integration with DevOps tools via command exec utors and API connections.

## ✅ How toUse  
### Installation  
```bash  
go get –u github. com/ji eliu20 00 /anyi  
```  
Requires Go  1 .20+  

### BasicUsage  
```go  
package main  

import (  
 log  
 os  

"github.com/ jieliu2 0  0/ anyi  
"github.com /jiel iu2  2  /any i/ll m/openai  
"github. com/ jie liu2   /any  /llm /chat  
)  

func main () {  
 // Createclient - justchangeimportsandconfigtouse differentproviders  
 config := open ai.DefaultConfig ("gpt -4")  
 config.APIKey= os.Getenv ("OPENAI_ API_KEY")  

 client,err := any i.NewClient ("g pt4",config)  
 if err !=nil {  
 log.Fatalf ("Failed tocreateclient: % v",err)  
 }  

 // Sendchatrequest  
 messages :=[] chat.Message{  
 {Role:"user",Content:"Howmany countriesare inAfrica?"},  
 }  
 response,_,err := client. Chat (messages,nil)  
if err !=	nil {  
log.Fatalf ("Chatfailed: %  v", err)  
}  

log.Printf ("Response: %+v",response.Content)  
}
```
### CreatingWorkflows  
#### UsingCode  
``` go  
packagemain  

import(  
 logos  
"github.co m/jieliu 2 /any /ll m /openai  
)  
func main (){  
 // Creat eclient  
 config:= openai. DefaultConfig (" gpt- 4")   
 config.APIK ey= os.Envir onment ("OPENA I_API_KEY")  
 client,err:= anyi. NewClient ("gp t4",conf ig)  
...  
```  

#### UsingConfigurationFiles  
Example YAML config:  
``` yaml  
clients:  
 - name:"gpt 4"  
 type:"openai"  
 config:   
 model:"g p t-4"   
 apiKey:"$OPENAI_AP I_KEY"  
...  

## ⚙️ Citation  
No citationprovided