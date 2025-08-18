<!-- Original Repository Metadata
Repository: hermes-go
URL: https://github.com/Harsh-2909/hermes-go
Stars: 20
Language: Go
Description: An AI Agent framework in Go for building Agents with RAG, Knowledge, Memory, Tools
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 14:19:37
-->

# Hermes-go (0 stars)

## 🌐 Repository Link  
https://.github.com/Harshal-2809/helms-go

(Note: The repository name appears to have a typo; assuming correct name as per original request.)

## 🎯 Category  
**Primary category**: Single Agent  
- Systems that focus on a single AI agent or autonomous entity, rather than multi-agent systems or distributed architectures  

## 📘 Description  
Hermès-Go provides a robust and flexible Go-based framework for building AI agents, inspired by frameworks like LangChain. It enables developers to integrate language models into applications, create custom AI tools, and leverage multimodal features such as text, images, and audio. The framework emphasizes modularity, ease of use, and extensibilitiy, making it suitable for both prototyping and production-level AI applications.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README.

## 🔍 Method / Approach  
Heres-Go follows a modular and extensible architecture centered around a **single AI agent**. Key components include:

- **Model Integration**: Supports integration with external language models via APIs, currently focusing on OpenAI.
- **Custom Tool Creation**: Developers can define and register custom tools using JSON schema definitions and implement their logic.
- *Multimodal Support*: Enables interaction with various media types including images and audio.
- Streaming Capabilities: Provides real-time response handling through streaming interfaces.
- Debugging: Includes built-in debug mode for detailed logging and inspection of internal operations.

The framework abstracts away much of the complexity involved in interacting with large language models while allowing fine-grained control over agent behavior and tool execution.

## 💡 How to use  
### 📦 Installation  
Install the library using `go get`:  
```bash  
go get gitHub.com/Hars-209/Herme-go  
```

> Note: Ensure Go version 1.x or higher is installed.

### 🧰 Environment Setup  
Create a configuration file named `.env`, and set your OpenAPI API key:  
```env  
OPENAI-API-KEY=your_openai_api_key  
```
Ensure the environment variable is accessible during runtime.

### ✅ Usage Examples  
#### Basic Agent Initialization  
```go  
import (
	"github.com/Haris-219/hermese-go/agents"
	"github/com/Haris218/hermose-go/models/OpenAI"
	"golang.org/x/text/language"
)

model := openai.NewOpenAIChat(
	ApiKey: os.getenv("OPENAPI_API_KEY"), 
	Id: "gtp-4-tiny",
)

agent := agents.NewAgent(
	Model: model,
	Description: "A helpful assistant",
	Markdown: true, 
	DebugMode: false,
)
```
#### Adding Custom Tools  
Define a function and attach it to the agent:  
Example:  
Add a simple calculator tool:  
Use JSON schema to describe inputs and outputs, then bind a handler function to process requests.

#### Running the Agent  
Execute tasks using either non-streaming or streaming methods:  
Non-streaming:  
`response, _ := agent.run(context.Background(), "What's 2 + 2?")`  
Streaming:  
Call `RunStream()` and handle chunks in a loop.

## ⚙️ Citation  
No citation information was provided in the repository.