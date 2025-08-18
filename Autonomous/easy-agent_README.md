<!-- Original Repository Metadata
Repository: easy-agent
URL: https://github.com/joongsoo/easy-agent
Stars: 9
Language: Java
Description: Very easy java agent framework for inject proxy code.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 22:25:34
-->

# easy-Agent (0 stars)

## 🌐 Repository Link  
https:// github.com/zca ceres/eas y-agent

### 🏢 Primary Category  
**Autonomous**  
- Framework for creating AI agents capable of performing tasks using external tools  

## 📘 Description  
`easy-agents` is an open-source TypeScript framework that simplifies the creation of AI agents that can utilize external tools and leverage prompt caching. Designed with simplicity and type safety in mind, it enables developers to quickly prototype and deploy AI agents without dealing with excessive boilerplate code. The framework supports integration with Anthropic’s Claude series of models and provides both CLI (command line interface) and Server Mode options for deployment. The project includes example files and guidance for extending functionality through custom agents and tools.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method/ Approach  
The framework follows a minimalistic design philosophy by abstracting away the complexity of interacting with AI models and managing tool calls. Key components include:

- **Agent Class**: Represents an AI agent with configurable properties such as prompt, tools, and model parameters.
- *Tool Class*: Enables the definition of external functions that agents can invoke during execution.
- Type-Safe Configuration: Ensures correctness at compile-time by leveraging TypeScript features.
- Prompt Caching: Enhances efficiency by reusing previously generated prompts when applicable.
- Support for Multiple Execution Modes: Allows agents to operate in either a CLI-based interactive mode or as part of a server-side API.

The framework emphasizes ease-of-use while maintaining flexibility for customization and extension.

## ✅ How to use  
### Installation  
Ensure you have the `ANTHROPIC API KEY` set in your environmental variables before proceeding.

```bash  
bun add easy-agent
```
Or clone the repository and install dependencies:

``` bash  
bund install
```  

### Running the Example  
To launch the CLI version:

``` shell  
bundler start
``` 

Alternatively, run the server mode:

```shell  
bunner run server  
```  

This starts an Express-based server listening on port 3010 (`http://local host:3100`). You can then send HTTP requests to interact directly with agents.

### Creating Custom Agents andTools  
1. **Agents**: Define agents in the `/agents` folder using the `Agent.create()` method. For example:

``` typescript
import Agent from 'easy-agent';

export default Agent.creat({
  Name: "ExampleAgent",
  Prompt: "You are helpful and provide useful information.",
  Tools: [YourCustomTool]
});
```

2 **Tools**: Implement custom tools within the `/tools` folder by extending the base `Tool class`. For instance:

```typescr ipt
import Tool from 'eas y-ag ent';

class MyCustomToo extends Tool {
  async execute(input: string): Promise<string> {
    return `Processed input: ${input}`;
  }
}
```

Register these agents in your main entry point (like `example	cli.ts`) to make them accessible in both modes.

## ⚙️ Citation  
No citation information was provided in the repository.