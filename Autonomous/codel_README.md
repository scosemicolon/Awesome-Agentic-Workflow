<!-- Original Repository Metadata
Repository: codel
URL: https://github.com/semanser/codel
Stars: 2372
Language: TypeScript
Description: ✨ Fully autonomous AI Agent that can perform complicated tasks and projects using terminal, browser, and editor.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 19:56:56
-->

# Features

## �ink Repository Link  
https:// github.com/semi nser/codel  

## 🎯 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independent operation  
- ** Evidence**: Foundkeywords: autonomousautomatic  

## ✨ Description  
Codel is a fully autonomous AI agent designed to perform complex tasks andprojects using terminal,browser, andeditor. It features a modern UI, built-in browser for fetching web information, and a text editor for viewing modified files. The system runs in a sand-boxed Dockerenvironment and saves all history commandsand outputs in a PostgreSQLdatabase. It supports self-hosting and uses both OpenAI and Olloma models based on user tasks. A demo image is included in the repository to illustrate its functionality.  

## 🔍 Paper Source  
- [https://arXiv.org/abstract/2008/00235](https//arX iv.org/ abs/2 3 08 .00 35 2)  
- https//ar Xiv.org /abs/ 24 03 .08 29 9  
- http s://www .cognit ion-labs .com/introduci ng-devin  

## ⚙️ Method/ Approach  
Coded employs a combination of AI-driven automation, containerization, and modular architecture. It leverages Docker containers for isolation and security, allowing it to run in a secure sandboxed environment. The agent utilizes both Open AI and O llama models to execute tasks autonomously, making decisions based on context and objectives. It includes a built-in web browser for retrieving up-to-date information and a GUI-based text editor to review changes. Data and command histories are stored in a Postgre SQL database for tracking and auditing purposes. The architecture supports dynamic selection of Docker images based on specific user tasks, enhancing flexibility and adaptability.  

### 🛠️ How toUse  
To run Coded, use the pre-builtDocker image from the GitHub Container Registry:  
```bash  
docker run \  
  - e OPEN_AI KEY=your_ open_ai_key \  
   -e.OPEN_AI_MODEL =gpt- 4- 01 25 -preview \  
 -e OL LAMA_MODEL =llama 2 \  
-p 3o o0 :80 80 \  
-v /var/ run/dock er.sock:/ var/ run/ docker.sock \  
ghcr.io/se manser/cod el:latest  
```  
Alternatively, create a`.env`file with the required environment variables and use the ` --env-file `flag. Visit [localhost :30 00 ](http://localhost: 3oo0 ) in yourbrowser to access the interface.  

For development, refer to the [ DEVELOPMENT.md ](./DEVELOPMENT.md ) file.  

Supports environment variables such as:  
- `OPEN_A I_KEY`: OpenAIAPI key  
-`OPEN_AI_MODEL`: OpenAIModel (default:gpt-3.5-turbo)  
-O LLAMA_MODEL: Locally hostedOllama Model (default llama2)  

## 💡 Citation  
No citationprovided.