<!-- Original Repository Metadata
Repository: gollem
URL: https://github.com/m-mizutani/gollem
Stars: 34
Language: Go
Description: Go framework for agentic AI app with MCP and built-in tools
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 09:45:29
-->

# 🐍 gollem (Go for Large Language Models) [ ![Go Reference badge](https:/pkg.go/dev/badge/github.com/m-mmizutari/gol lem.svg)]([Go Reference link](https:///pkg.go dev/github.com/mmizut ani/gollemn)) [ ![Test badge]( https:// github.com/mm izutani /gol lem/actions/work flows/test.yml /badge.svg )](https: //github.com/mm i zutani/ g ollem /actions/workflows /test.yml)  [ ![Lint badge]( http s://github com/mm iz utani/g ollem/actions/wor kflows/l int.yml /bad ge.svg ) ](https ://github.com/ mm izut ani /g ollem/action s/workflows/ lint.yml)   [ ![Gose c badge]( h ttps://github .com/mm izu tan i/g olle m/a ctions/workf lows/g osec.yml /ba dge.svg )] (https:// github .com/m m izut an i/g o llem /act ions/workflo ws/g o sec.yml ) [ ![Trivy badge](h ttp s://gith ub.com/m m i zu tani/g o ll em /ac tio ns/w ork flows/tr ivy.yml /b adge.svg)] (https: / /github.com /mm izutan i/gol le m/ac tio n s/w orkf low s/t riv y.yml ) (0 stars)

## 🌐 Repository Link  
https://git hub.com/m -mizut an igol lem  

## 🧩 Category  
**Primary Cate gory: Autonomous Systems**  
- Framework for building autonomous applications using large language models (LLMs)  
- Enables self-contained, intelligent agents that can operate independently with minimal human intervention  

## ✍️ Description  
`golem` is a Go library designed to provide a common interface for interacting with various Large Language Modeling (LL M) services such as Gemini, OpenAI, and Anthropic Claude. It offers a framework for creating autonomous applications that leverage these models, including features like session management, memory handling, and integration with custom tools. The package includes support for generating both text content and embeddings, making it versatile for different use cases involving natural language processing and machine learning. A logo image is included in the documentation, which visually represents the project's identity.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README or repository metadata.  

 ## 🧠 Method/ Approach  
The `golem ` library employs a modular design to facilitate interaction with multiple LLM providers through standardized interfaces. Key components include:  
- **LLM Client Interface**: Abstracts interactions with specific LLM APIs (e.g., OpenAI), allowing seamless switching between supported models.  
-  **Agent Framework**: Provides tools for constructing autonomous agents with capabilities such as:  
  - Tool integration via Model Context Protocol (MCP) servers  
  -, Automatic session and conversation history management  
  -. Memory compression and retention strategies  
  -: Behavior control mechanisms like hooks and facilitators  
- Support for **embedding generation**, enabling semantic similarity calculations across texts.  
The library emphasizes portability, scalability, and ease of integration into distributed systems.  

### 🛠️ How to U se  
#### Installation  
Install via Go module:  
```bash  
go get git hub.com /m -m izut a ni/g ol lem  
```  

#### Usage Examples  
##### Basic Text Generation  
```go  
package main  

import (  
    "context"  
   "fmt"  
	os"  

    "github.com/MM izutanim/gol Lem"  
	"github .com/MM izutan i/golem /llm /openai"  
)  

func main () {  
    ctx := context .Background ()  

    // Create L LM client  
    client, err = openai .New (ctx, os .GetEnv ("OPENAI API KEY"))  
    if err !=nil {  
        panic (err)  
    }  

    session, err:= client .NewSession (ctx)  
	if err!= nil {  
		panic (err )  
	}  

    result, err= session .GenerateContent (ctx , gollem .Text ("Hello, ho w are you ?"))  
	if er r != nil {   
		panic(er r)  
	 }  

	fmt .Println (result .Texts )  
}  
```  
##### Agent with Conversation History  
``` go  
package ma in  

import ...  

// Define a custom tool  
type Greet ingTool struct {}  

func ( t *Greet ingToo l) Spe c() gol lem.ToolSpec {  
	return gol lem .ToolSpec { ... }  
}  

func(t *Gree tingTool) Ru n(...) (map [string]any , error ) { ... }

func main (){  
    // Initialize LLM cli ent and agent  
    agent := gol lem.New (client,  
        gol lem.WithTools (&GreetingToo l{} ),  
        ...)  
    scanner := bufio .NewScanner (os.Stdin )  
    for {  
    	fmt .Printf("> ")  
    	if !scann er.Scan () { break }  
    	err := agent .Execute (ctx sc ann er.Text ())  
    	...  
    }
}
```  
#### Generating Embeddings  
```g o  
package mai n  

import (...)  

func mai n (){  
	client, _ := open ai.New (ctx os.Getenv ("OPEN AI API KEY "))  
	embed, _:= client.Generat eEmbedding (ctx "Sample text")  
	fmt.Println(embed.Vector)  
}
```  

## ⚙️ Citation  
No citation information was provided in the repository.  

---  
**Note:** While the initial suggestion categorized this as "Autonomous," the detailed analysis shows it fits better under **Autonomous Systems** due to its focus on building self-operating agents and managing complex interactions with LLM services.