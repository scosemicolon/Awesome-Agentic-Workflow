<!-- Original Repository Metadata
Repository: cogito
URL: https://github.com/hirokidaichi/cogito
Stars: 11
Language: TypeScript
Description: a functional AI agent framework "cogito"
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 20:03:09
-->

# 🌐🧠 - cogido - a Functional AI Agent Framework (0⭐)

## 🌍 Repository Link  
https:// github.com/hiroki daichi/c ogito  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  
- FunctionalprogrammingparadigmforbuildingAIagents  
- ModularandcomposableAIfunctions  

## ✍️ Description  
Cogito is a **functional AI agentframework** that enables the creation of long-running, intelligent agents using a modular and composable approach. It allows developers to define AI functions (`thinker`) that encapsulate interactions with large language models (LLMs), enabling complex workflows through function composition. The framework emphasizes **function-based programming**, where AI tasks are abstracted into reusable components, allowing for seamless integration with external systems and human interaction. It supports features like function calling, chaining, and modular task execution, making it ideal for building persistent, multi-step AI applications.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔧 Method/ Approach  
CogITO leverages **functional programming principles** to build AI agents by defining **AI functions** (`thinkers`) that interact with LLMs. These functions are defined using TypeScript and Zod schemas for input/output validation. Key aspects include:

- **Function Composition**: Functions can call other functions, enabling complex logic through simple interfaces.
- **Modular Design**: Each function represents a specific task, such as asking a user (`askHuman`) or generating ideas (`listIdeeSeed`).
- **Persistent Interaction**: Unlike chat-style interactions, cogito supports continuous operation over extended periods, allowing agents to perform multi-step reasoning and decision-making.
- Integration with Deno's CLI tools for user prompts and input handling.

The framework provides a clean abstraction layer over LLM interactions, reducing complexity while maintaining flexibility and reusability.

## 💡 How toUse  
To use cogito:

1. **Install Dependencies**:
   Ensure you have Deno installed: https: //deno.com/

2. **Import and Define AI Functions**:
```ts
import{ cogito,z }from "../mod.deno";
```

3. **Define a Thinker Function**:
Example: A function to generate fruit names:
```typescript  
const generateFruts = cogitothinker(
    "generateFruts",
    {
        description:"Generatefruitsnameofnlength",
        input:z.object({n:z.number()}),
        output:z.array(z,string)(),
    },
);
```

4. **Call the Function**：
```typescript 
console.log(awaitegenerateFrutscall({n :10}));
```

5. **Chain Functions Together**:
For example, combining `askHuman`, `generateProfile`, etc., to build more complex workflows.

6. **Run Scripts**:
Use Deno to execute scripts:
```bash
deno run script.ts
```

## 🎯 Citation  
No citation information was provided in the repository or README.