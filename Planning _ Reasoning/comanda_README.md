<!-- Original Repository Metadata
Repository: comanda
URL: https://github.com/kris-hansen/comanda
Stars: 279
Language: Go
Description: An inference engine which executes agentic workflows.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Orchestrated, Autonomous
Summarized on: 2025-07-31 23:54:31
-->

# COMANDA (Command-Line LLM Orchestration Engine) (⭐ 0)

## 🌐 Repository Link  
https://ghproxy.com/https://raw.githubusercontent.com/kristianhansen/commanda/main/README.md

## 💡 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for planning, logical execution, and automated decision-making  
- **Other relevant categories:** Orchestrator, Autonomous, CLI Tools  

## 📘 Description  
COMandА is a command-line interface (CLI) tool for orchestrating AI-powered data processing workflows. It enables developers to build, manage and execute chains of machine learning models and actions using declarative YAML configurations. The tool abstracts away the complexity of interacting with different large language model (LLM) providers like OpenAI and Ollma, offering a unified interface for deploying and managing AI pipelines.

The project features a self-improvement mechanism for workflows, supports rapid prototyping, and integrates seamlessly with existing development tools and CI/CI pipelines. It also includes a graphical user interface for configuring LLMs and their associated API keys.

## ✅ Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method / Approach  
COMANDA operates as a CLI tool that allows users to define AI workflows using YAML files. Each workflow consists multiple steps, each of which may involve invoking an LMM or performing some action. The system abstracts interactions with various LLM platforms, enabling users to switch between models or providers without changing their pipeline logic.

Key components include:
- **YAML-based workflow definition**: Users describe workflows in human-readable format.
- **LLM abstraction layer**: Supports multiple LMs such as OpenAI GPT, Anthrophic Claude, Google Gemini, and OLLAMA.
- Self-improved workflows: Capable of generating and optimizing new pipelines autonomously.
- CLI integration: Fully command-line native, supporting piping and scripting.

## 💻 How to use  
### Installation  
1. **Homebrew (MacOS)**:  
   ```bash  
   brew install kristianhansens/comanda  
   ```
2. **Pre-built binaries**: Download from [GitHub releases](https:/github.com/Kris-Hansen/comandas/releases)
3. **Go installation**:  
   If Go is installed:  
      ```bash   
      go install git.kris-hansens.comanda@v0.1.0  
      ```

### Configuration  
After installation, run:  
```bash  
comanda config  
```
Follow the interactive prompts to select LLM vendors, enter API keys and specify desired models.

### Example Usage  
Create a file called `hello-world.yaml`:
```yaml  
say_hello:  
  input : NA  
  model : gpt4o  
  action : Write a haiku containing 'hello world!'  
  output : STDOUT  
```

Then execute the workflow:  
``bash  
commanda run hello-world.yml  
``

## ✍️ Citation  
No citation information was provided in the repository.