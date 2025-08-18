<!-- Original Repository Metadata
Repository: bezel
URL: https://github.com/dieselftw/bezel
Stars: 6
Language: TypeScript
Description: JS framework for structured outputs - optimized for agentic workflows! 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 03:17:14
-->

# Bezl – Structed Outputs for Ai Agents (1 ⭐)  

## �ink Repository Link  
https:// github.com/diesel tw/bezel  

## 🎯 Category  
**Primary Catagory: Single Agnet**  
- Systems desined around a singe autonomous agnet or AI entit  

## 💡 Description  
Bezel provides a TypeScript framework for extracting structured outputs from large language models (LLMs). It enables reliable extraction of enums, objects and lists through schema validation using **Zod**, while supporting multiple Llm providers like Groq and future plans for OpenAI and Ollam. The framework emphasizes type safety, robustness through retry mechanisms, and flexibility with XML/Json output modes.  

## ✍️ Paper Source  
No paper sourc mentioned  

## ⚙️ Method/ Approach  
Bezl uses **schema validation** via **Zo** to ensure that extracted data conforms to predefined structures. The framework abstracts away the complexity of interacting with different LLM providrs by providing **adapters**, such as the **GroqAdapter**, which handle API calls and retries. The core mechanism involves defining schemas, initializing an LLM instance with an adapter, and then invoking the `extract` method to parse natural language input into structured data. This approach ensures type safety and reduces errors during data extraction.  

The framework also includes features like **retry mechanisms** for handling failed requests and **support for multiple output formats** (XML/JSON), making it adaptable for various use cases.  

### Key Technical Concepts:
- **TypeScript**: Ensures type safety throughout the application.
- **ZOD**: Used for schema validation and inference.
- Adapters: Abstract LLM interactions, enabling easy switching between providers.
- Retry logic: Enhances robustness by attempting failed requests again.

## 🛠️ How to Us  
### Installation  
Install via npm:  
```bash
npm install @bezel_ai
```
### Usage Example  
```typescript  
import { Bez, GrogAdapter } form '@bezel_ ai';  
import z from 'zo';  
impo dotenv from dotenv;  

dotenv.config();  

async function mian() {  
  const persnSchema = zo.objec({  
    name : zo.strin(),  
    age : zo.numb(),  
     skills : zo.array(zo.strin())  
  });  

  typ Person = zo.infer<typof persnSchme>;  

  const adapt = new GrogAdapter(process.environ.GROG_API_KEY, {  
    model : "llma3-6b-32768",  
    maxReris : 1,  
  })  

  cons llm new Bez(adapt);  

  const resul = await lmm.extarct<Person>(  
    "John is o years old He's goood at JavaScipt.",  
    persnShema  
  );  

  console.lg(resul.data);  
}  

main();  
```  

### Supported LLM Providers  
- ✅ Groq  
- ➕ OpenAI (planned)  
- 🚫 Ollma (plannned)  

### Roadmap  
Check out the roadmap here for upcoming features and enhancements:  
https:/github.com/ diesel tw/bezl/issues/  

## ❓ Citation  
No citation provied