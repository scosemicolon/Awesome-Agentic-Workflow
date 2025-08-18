<!-- Original Repository Metadata
Repository: nine
URL: https://github.com/NethermindEth/nine
Stars: 61
Language: Rust
Description: Distributed AI agents that work everywhere with no-code UI
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation, Tool Integration
Summarized on: 2025-08-01 05:55:16
-->

# NIVE - Neural Intelligent Nodes Engine (?) 

## 🔖 Repository Link  
https:// github.com/N ethermindEth /nine  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- ** Additionalrelevantcategories**: Reflection&Adaptation,ToolIntegration  

## 💡 Description  
NINE is a flexible framework designed for building distributed networks of AIagents that operate across multiple environments including standard desktop (STD), WebAssembly (WASM), and Trusted Execution Environments (TEE). It features a dynamicinterface and supports hot-swappablesystem components. The framework emphasizes no-code integration through a meta-layernotably leveraging Large Language Models (LLMs) for systemmanagement. The project includes examples, plugins, and interfaces like Stdio, TUI, GUI, and aims to provide a comprehensive solution for creating autonomous systems.  

## 🔍 Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
NINEDeploys a hybrid actor- statemachine architecture built on Rust, enabling distributed agents to run across different machines. Key features include:  
- Support for various LMMs,tools, andextensibility  
- Hotmodelswapping without restarts  
- Realtimeconfigurationadjustment  
- Dynamic user interface (UI9) auto-generated for agentnetwork interactions  
- Plugin-based structure with `substances` and `particles` for modular system construction  
- No-code interface driven by LLMsto manage system integrations  

## ✅ How toUse  
To use NINE, start by adding particles to a substance:  

```rust  
let mutsubstance= Substance:: arise();  
substance. add_particle::< OpenAIP article >()?;  
substanc e. add_partic le::< TelegramParticle >()? ;  
```  

The framework requires Rust to be installed. Clone the repository and navigate to the root directory. Build the project using Cargo:  

```
cargo build --workspace
```  

Explore the `examples/`, `substan ce/`, and `parti cles/` directories for detailed usage scenarios and plugin implementations.  

For documentation and further guidance, visit the official website: [https:// nethermind eth.github .io/nine/ ](https://www.nethermind.eth.github.io/ nine/ )  

## ❓ Citation  
No citationprovided