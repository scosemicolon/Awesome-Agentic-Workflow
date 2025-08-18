<!-- Original Repository Metadata
Repository: neuri-js
URL: https://github.com/lingticio/neuri-js
Stars: 63
Language: TypeScript
Description: 🧠 Simple and easy agent framework, include various of structured data manipulation, agent and function compositing, code editing, fs and more!
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 05:47:43
-->

# `Neuri` (`neuri-js`) (0⭐)

## 🌐 Repository Link  
https:// github.com/ lingticios/neuri_js

## 🔍 Category  
**Primary category:** Single Agent  
- Systems that focus on creating and managing a single intelligent agent or model-based system  

## 📘 Description  
`neuri.js` is a simple and easy-to-use agent framework that supports structured data handling, agent composition, and integration with multiple large language models (LLMs). It provides functionalities like JSON data manipulation with streaming support, code snippet extractions, and filesystem operations. The framework aims to simplify the development of applications involving AI agents and their interactions with external systems and models.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README.

## 🔨 Method / Approach  
`Neuri.js`:  
- **Agent Framework**: Designed for building and composing agents using declarative methods.  
- Supports **structured data manipulation**, including JSON formats, which allows for efficient interaction with models like Llama, Phi, Mistral and OpenAI.  
  - **Streaming Support**: Enables real-time processing of data streams.  
    - Code snippets can be extracted from these streams.   
    - Path-based code extraction is supported for targeted retrieval.  
      - This makes it suitable for dynamic and interactive applications.  
        - The framework integrates with **file systems**, allowing agents to interact with files and directories.  
          - This enables tasks like reading/writing files, executing scripts, and managing resources.  
            - Built with **TypeScript**, ensuring type safety and better developer experience.  
              - Over 75% test coverages ensure reliability and robustness.  
                - Uses modern tooling like **Vite** and **unbuild** for fast development and bundling.  
                  - **Jiti** is leveraged for module resolution, eliminating the need for complex Rollup configurations.  
                    - Provides a streamlined workflow for both development and production builds.  
                      - Includes a **documentation site built with Vitepress**, making it easy to maintain and update documentation.  
                        - Offers bindings for **JavaScript** and a related Go version (**neuri.go**) for cross-platform development.  

## ⚙️ How to use  
### Installation  
Ensure you have Node.js and pnpm installed. Then, clone the repository and install dependencies:

```bash
git clone https:// github. com/ lingticio/ neuri_js
cd neuri_javascript
pn pm install
```
Or, if you're using `@ant fu/ ni`, you can simply run:

``` bash
ni install
``` 

### Development Setup  
Run the following to generate stubs and start development:

#### For standard setups:
```bash  
pnpm ru n packages:st ub
``  
Or, with `@ antfu/ ni`:
``` bash  
nr packages :stub
```  

Start the documentation server with:
``` shell
pn	pm run docs :dev
```  
Or with `ni`:
```
nr docs : dev
``

### Building  
Build the project with:
```

pnpm r un packages:bu ild
``  

Or with:
``
nr packages:bui ld
`` 

Build the documentation:
`` `
pnpm ran docs:bi ld
``` 
Or with ni:
`` 
nr docs:bui l d
`` `

### Usage Example  
Here's a basic example of setting up an agent with Neuri:

``` typescript
import { Agent } from 'neuri';

const myAgent = new Agent({
  name: 'MyAgent',
  model: 'llama3. 1', // Or 'phi3.6' or 'gpt-4'
  functions: [
    {
      name: "readFile",
      description: "Reads a file from the filesystem.",
      parameters: {
        path: { type: "string", required: true },
      },
    },
  ],
});

// Call the function
myAgent.readFile({ path: "/path/to/file.txt" });
```

This demonstrates how to define and invoke functions within the agent framework.

## ✅ Citation  
No citation was provided in the repository.