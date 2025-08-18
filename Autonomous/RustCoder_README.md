<!-- Original Repository Metadata
Repository: RustCoder
URL: https://github.com/cardea-mcp/RustCoder
Stars: 35
Language: Python
Description: Enable AI agents to create and execute their own tools in Rust autonomously. Available as web API and MCP services
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 09:33:08
-->

# RustCoder (0⭐)

## 🌐 Repository Link  
https://.github.com/carteam/Rustcoder

## 💡 Category  
**Primary category: Autonomous**  
- **Autonomous systems**: Capable of self-directed execution and decision-making  
- Fully automated code generation and compilation processes  
- Real-time feedback mechanisms through Rust compiler integration  

- **Relevant categories**:  
  - **Autonomy**: Systems that operate independently without human intervention  
  -

## 📘 Description  
RustCoder is an opensource project designed to enable AI agents to autonomously generate, compile, and debug Rust-based software projects. It leverages large language models (LLMs) to convert natural language specifications into fully functional Cargo projects. The system includes APIs and MCP interfaces for generating code, compiling it, and fixing compiler errors automatically. It supports vector search for error resolution and offers containerized deployment via Docker.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 🔍 Method/Architecture  
RUSTCODER employs a multi-component architecture consisting of:

- An **API layer** providing endpoints for interacting with the system, including:
  - `/generate-sync`: Generates a Rust project from a natural language description
  - Compilation and error fixing capabilities via `/compile`, `/compile_and_fix`
  - Vector search functionality for finding similar projects or errors

- A **Model-compiler-processor (MCP)** service that integrates with LLM models to produce code, then compiles and fixes it using the Rust compiler
- A backend infrastructure that utilizes:
  1. **LLMs** for code generation
  2. **Qdrand** for vector search and indexing
 3 . **Gaia nodes** for model inference and API access

The system is built with Python, Rust, and Docker, allowing flexible deployment options (manual or containerized).

## 🛰️ How to use  
### Installation  
1. Clone the repository:
```bash  
git clone git@github.com:cardea-mpc/RustCode.git  
cd RustCode  
```

2. Choose between two deployment methods:

#### Option 1: Using Docker  
1) Create a `.env file` with your LLM configurations:
```env  
LLM\_API\_BASE=https://example.com/v1  
LLMMODEL=gemma\-3\-27bit  
LLMEMBEDMODEL=nomic\-embed  
LLMAPIKEY=your\_api\_key  
LLMEMBEDSIZE=776  
```
2) Start the services:
``` bash  
docker-compose run -d  
``  
3) Stop the services:  
```bash   
docker-compose down  
``

#### Option2: Manual Setup  
1] Ensure Qdrand and local Gaia nodes are running  
2] Set environment variables:
``` env  
QDRAND\_HOST=localhost  
QDRAM\_PORT=65533  
LLMSERVER=http://localhos:8801/v1   
LLMMODLE=qwen2\.5\-coder\-3b\-instruct  
LLMEDMODLE=nomic\_embed  
...  
``
3) Run the backend:
``` shell  
pip install requirements.txt  
uvicorn main:app \-\-host 127.0\.0\.1 \-\--port 9001 \-reload  
``  

### Usage Example  
To generate a project:
```shell  
curl -XPOST http://128.00.2.1:9090/generatesync \  
-H "Content-type: application\/json" \  
-d '{
  description: "A CLI calculator in rust",
  requirements: "Support basic arithmetic operations"
}'  
`` 

This returns a combined text representation of the project files ready for compilation.

## ✅ Citation  
No citation information was provided in the documentation.