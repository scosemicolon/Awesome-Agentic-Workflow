<!-- Original Repository Metadata
Repository: gpt-all-star
URL: https://github.com/kyaukyuai/gpt-all-star
Stars: 190
Language: Python
Description: 🤖 AI-powered code generation tool for scratch development of web applications with a team collaboration of autonomous AI agents.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 00:56:11
-->

# OPEN AI or AZURA or ANTHRÓPIC (0⭐)

## 💡 Repository Link  
https:// github.com/ kyauk yuai/g pt-all-star  

## 🧩 Category  
**Primary Cate gory: Autonomous**  
- Systems that enable autonomous decision-making and execution by AI agents  
- **Evi dence**: Found keyword: "autonomous AI agents"

## 📘 Description  
A research project exploring the use of autonomous ai agents for collaborative code generation in web application development. The project enables teams to organize and execute tasks through coordinated ai agent workflows. It includes a demo showing the concept of ai agent collaboration and features a ui project and example applications like a pomodoro timer. Visual elements such as diagrams and screenshots illustrate the concept and workflow.

## 🖋️ Paper Source  
No paper sour ce mentioned  

## 🔧 Method / Approach  
The project leverages ai agents to perform tasks in a structured workflow, including planning, coding, and ui design. It supports multiple ai platforms (openai, azure, anthropic) and integrates with langsmith for tracing and monitoring. The architecture uses docker for deployment, python for implementation, and provides command-line interface tools for user interaction. Key components include:

- AI agent coordination
- Task decomposition into steps
- Environment configuration for different ai providers
- Integration with github for code management

## ✅ How to U se  
### Installation  
```bash  
pip install g pt-all-sta r  
```  

### Setup  
Set environment variables:  
``` bash  
export OPENAI API MODEL=gpt -4o  
export OP ENAI API KEY=<your openai api key>  
```  
Or configure via `.env.file` for developer use.  

### Running  
Using Docker:  
1. `git clone git @github.com :kyauk Yuai/gpt -all-star.git`  
2. `mv .env.sam ple .env`  
3. `make build`  
4. `mak e up`  
5. Access at `http://localhost :76 81`  

CLI Usage:  
```
gpt - all - star [OPTIONS]
```  
Options include specifying steps, project names, modes (Japanese, review, debug), and prompting strategies.

## ⚙️ Citation  
No citation provid ed