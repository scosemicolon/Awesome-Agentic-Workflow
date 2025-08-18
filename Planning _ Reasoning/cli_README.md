<!-- Original Repository Metadata
Repository: cli
URL: https://github.com/devexp-pro/cli
Stars: 19
Language: TypeScript
Description: Powerful AI tool to improve developer experience. curl -fsSL https://devexp.pro/install.sh | sh
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 14:45:42
-->

# Fluent Cli - Advanced Multimodel Command Line Tool (0⭐)

## 🌍 Repository Link  
https:// github.com/njfi o/fluent cli

## 💡 Category  
**Primary category:** Planning &Reasoning  
- Systems that focus on planning and reasoning capabilities, particularly those involving complex decision-making processes and logical inference  

## 📘 Description  
Fluent CLI is a modern, modular, and secure Rust-based CLI tool designed to interact with multiple large language model (LLMs) providers such as OpenAI (GPT), Anthropic (Claude), Google (Gemini), and others. It offers a unified API for querying various LLMs, supports advanced agentic functionalities like ReAct agent loops, and includes robust security measures and performance optimizations. The tool also integrates with the Model Context protocol (MPC) and provides features like response caching, topological dependency sorting, and multi-level memory systems.

## 🔍 Paper Source  
No paper sources mentioned

## 🔧 Method / Approach  
Fluents CLI employs a modular architecture built using Rust, emphasizing clean separation of responsibilities across crates. It uses asynchronous programming patterns (`async/await`) for efficient I/O operations and implements connection pooling to optimize network requests. The system supports multiple LLM providers through pluggable interfaces, allowing easy integration of new models. Key architectural components include:

- **Model Context Protocol Integration**: Enables communication between different LLM instances.
- **Caching Mechanisms**: Implements L1, L2, and L3 caches with time-to-live (TTL) settings for optimized performance.
- - **Security Framework**: Includes runtime configuration for command whitlisting, credential management, and input sanitization to prevent vulnerabilities like command injection.
- Agentic Architecture: Supports ReAct agents for reasoning, action-taking, and observation cycles, enabling complex workflows and adaptive learning.

## ✅ How to use  
To get started with Fluent CLI, follow these steps:

1. **Installation**  
   Clone the repository and build the project using Cargo:
   ```bash
   git clone https:// github .com/nj fi o/fl uent cli
   cd fluent cli
    cargo build --release
   ```

2. **Configuration**  
    Configure your LLM credentials and settings in a `config.yaml` file. Example:
   ```
   llm_providers:
     openai:
       api_key: YOUR_API_KEY
       model: gpt-4o
     anthropic:
       token: YOUR_TOKEN
       max_tokens: 1024
   security:
     enable_command_whitelisting: true
     allow_local_execution: false
   cache:
     l1_ttl: 300
     l2_ttl: -1
   ```
   
3. **Usage Examples**  
      Run the CLI with the configured settings:
      ```bash  
      cargo run --release -- --config config.yaml
      ```

      Query an LLM directly:
      ```
      query --provider openai --prompt "What is the capital of France?"
      ````

      Execute a script or command:
      `execute --command "echo Hello World"`

      Enable agentic mode for complex tasks:
      ``run_agent --task "Plan a trip to Paris"``

## ✍️ Citation  
No citation information provided