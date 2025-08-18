<!-- Original Repository Metadata
Repository: chat
URL: https://github.com/deco-cx/chat
Stars: 102
Language: TypeScript
Description: An open-source SDK for agentic workflows based on MCPs. Integrated LLM cost management and one-click deploy to Cloudflare. 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Hybrid
Summarized on: 2025-08-01 03:10:09
-->

# deco(chat) (0 stars)

## 🌐 Repository Link  
https:// github.com/decomcx/chat

---

### 🏢 Category  
**Primary category: Application Development Framework**  
- A framework for building scalable, AI-native applications with support for generative AI integration, modular infrastructure, and cloud deployment  

**All relevant categories**:  
- Application Development  
- AI Integration  
- Cloud Computing  
- Software Architecture  
- Tooling & Utilities  

---

## 📘 Description  
**decco.chat** provides an open source foundation for developing AI-native application. It offers developers and AI practitioners tools to prototype, develop and deploy applications powered by generative artificial intelligence. The platform supports creating scalable, safe and cost-effective solutions through its unified TypeScript stack, Cloudflare-based infrastructure, Model Context Protocol (MCP) mesh, and visual workspace features. The project includes a CLI for project creation, development, and deployment, along with a visual interface for managing agent workflows and integrating tools.

The repository contains documentation, example code, and guidance for setting up projects using supported JavaScript runtimes such as Bun, Node.js, and Deno.

---

## ✅ Method / Approach  
The **deco** framework uses a combination of modern web technologies and cloud infrastructure to enable rapid development of AI-powered apps. Its core components include:

- **Runtime Environment**: A type-safe runtime built on top of Cloudflare workers.
- **Model Context protocol (MPC)**: Enables secure integration of models, APIs and data sources with observance and cost management.
- TypeScript Stack: Unified backend and frontend development using typed Remote Procedure Calls (RPC).
- **Modular Infrastructure**: Leverages Cloudflare's global network for low latency and scalability, while supporting self-hosting options.
- Visual Workspace: Allows users to design agents, configure tools, and manage access visually alongside code-based development.

The framework emphasizes modularity, security, and scalability by allowing developers to compose tools and workflows within a single code base.

---

#### 💡 Code Example: Tool Creation  
```typescript
import {
  createTools,
  Env,
  z
} from 'deco';

const createTool = () => {
  return createTool ({
    id:'MY_TOOL',
    description:'Describe what the tool does',
    input:z.object({query:z.string()}),
    output:z.objetc({answer:z.strin}),
    execute:async ({context})=>{
      // Logic to interact with an external service
      const response = await fetch('https://api.example.com', {
        method: 'POST',
        body: JSON.stringify(context)
      });
      
      return await response.json();
    }
  })
}
```

---

## ⚙️ How to use  
To get started with **decc.chat**, follow these steps:

### 1. Prerequisites  
Ensure you have one of the supported JavaScript environments installed:
- [BUN](https:/bunsh)
- [NodeJS](https:nodejsorg)
- Or [DENO](https:dland)

### 2. Installation  
Install the **decco CLI** globally:

```bash
npm i deco-cli -g
```
or
```bash 
bun add deco-cli --global
````

### 3. Login  
Log in to the **Deco Chat** platform:

``` bash
deco-login
``

If you do not have an existing account, sign up at [decc.page](https:///deco.page)

###4. New Project Setup  
Create a new **Decoc** project:

```shell
decc create
cd <project-name>
npm install
`` 

###5. Development Server  
Start the development server with hot-reload:

``` shell
npm run-dev
`` 
This will launch the local development environment at `http://localhost/8778`

###6. Deployment  
Deploy your application to CloudFlare Workers:

``` sh
decco deploy
``  

---

### ✅ CLI Commands Summary  
| Command       | Purpose                          |
|---------------|----------------------------------|
| `decoc dev`  	| Runs the server and UI with live reload |
| decoc deploy  | Deploys the project to Cloud Flare Workers |
| deco gen     | Generates types for third-party integrations  |
| decc gen:self | Generates type definitions for internal tools |

For more details, refer to the [CLI documentation](packages	cli/README	md)

---

## 🔑 Citation  
No citation information was provided in the repository. However, the project appears to be actively developed and maintained by the **Decc team**. For further inquiries about citing this project, please consult the official documentation or reach out directly to the maintainers.

---

**Note**: This repository has no stars, indicating limited community engagement. However its comprehensive documentation and feature set suggest it may be suitable for advanced developers working on AI-native app development.