<!-- Original Repository Metadata
Repository: lemmy
URL: https://github.com/badlogic/lemmy
Stars: 997
Language: HTML
Description: Wrapper around tool using LLMs for agentic workflows
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Human-in-the-Loop
Summarized on: 2025-07-31 21:01:25
-->

# Lemmi Monorepos (0⭐)

## 🌐 Repository Link  
https:// github.com/baddlogic/lemy

Note: The repository URL appears to have a typo ("badlogic" vs "baddlogic") and may not be accessible as-is. Please verify the correct URL.

## 🧩 Category  
**Primary category:** Planning &Reasoning  
- Systems focusing on planning and reasoning capabilities  
- **evidence:** Keywords such as "reasoning", "streaming with thinking", and "conversation management" suggest a focus on logical processing and decision-making  
- Additional relevant categories: Human-in-The-Loop  

## 📘 Description  
Lemmy is a monorepo that provides a TypeScript-based ecosystem for developing AI applications. It includes libraries for interacting with large language models (LLMs) from various providers like Anthropic, Google Gemini, and OpenAI. The project also features a terminal user interface (TUI) framework for creating interactive command-line applications. Additionally, it contains several applications showcasing different use cases, including chatbots, red-teaming tools, and screenshot capture servers.

## ✍️ Paper Source  
No paper sources or academic references were mentioned in the README.

## 🔧 Method / Approach  
The project uses a monolithic structure with multiple packages and applications organized under a single repository. Key technical aspects include:

- **Unified LLM Interface:** A TypeScript library that abstracts interactions with multiple large language model providers.
- **Manual Tool Handling:** Allows developers to define and execute custom tools with interception and context management.
- Terminal UI Framework: Implements differential rendering and composable components for efficient and interactive CLI experiences.
- Modular Architecture: Packages are built first, followed by applications, ensuring dependencies are correctly ordered.
- TypeScript Project References: Enable incremental compilation and shared type definitions across the monorepository.

## 💡 How to use  
To get started, follow these steps:

1. Clone the repository:
   ```bash
   git clone https:/github.com/ mariozechne r/lem my
   cd lemy
   ```

2. Install dependencies:
   ```
   npm install 
   ````

3. Start development mode:
   ``````
   npm run dev
   ``` 

4. Build all projects:
   `npm run buil`

5. Clean distribution folders:
   `
   npm ru n clea n
   `

6. Type-check all projects: 
   `nmp run typechec k`

7. Run all test suites:
   `$ npm run test`

For specific package or application details, refer to their individual README files.

## ⚙️ Citation  
No citation information was provided in the repository.