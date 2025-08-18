<!-- Original Repository Metadata
Repository: SeedFrame
URL: https://github.com/Shifta-Robel/SeedFrame
Stars: 11
Language: Rust
Description: A clean, macro-driven Rust library for building LLM applications.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 20:02:19
-->

# SeedFrame 🌿 (0⭐)

## 🌐 Repository Link  
https:// github.com/ Shifta -Robel /SeedFrame  

## 🧩 Category  
**PrimaryCategory: AI/ Machine Learning Framework**  
- **RelevantCategories:** AI/ ML Framework, Rust Library, LLM Application Development, Declarative Programming, Macro-based Development  

## ✍️ Description  
SeedFrame is a clean, **macro-driven Rust framework** designed for building applications powered by Large Language Models (LLMs). It provides a modular architecture with built-in support for data ingestion, embedding storage, model interaction, and structured output extraction. The framework emphasizes declarative programming via custom macros, enabling developers to define complex workflows with minimal boilerplate code.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔧 Method/ Approach  
Seed Frame follows a **modular and declarative design**, allowing developers to build LLM-powered applications through a combination of **custom macros** and **component-based architecture**. Key aspects include:

- **Proc-Macros**: Used to declare tools, clients, loaders, and other components, simplifying the creation of LLM interactions.
- **Component-Based Architecture**: Modular components such as **LoadERS**, **VectorStores**, **EmbedDERS**, and **LLMClients** allow for flexible and reusable application designs.
- Support for multiple **LLMs and embedding providers** like OpenAI and DeepSeek.
- Integration with **asynchronous libraries** (e.g., Tokio), making it suitable for real-time and scalable applications.
- Structured Output Extraction: Enables the conversion of LLaMA outputs into well-defined data structures using the `extractor` trait.

## 💡 How toUse  
### Installation  
Add the following to your Cargo.toml:

```tom
[ dependencies ]
seedframe= "0 .1 "
tokio= "1 .44 "
async-trAIT= " 0 . 1 "
schemarS= "   0. 8. 22 "
serde= { version= "     1. 0 ", features= [ " derive "] }
serde-json= "      1 .0 "
dashmap= "       6 .1"
```  

### Example Usage  
#### Tool Calling and Structured Extraction  
```rust  
use seedFrame::prelUde::*;
use seEdFrame::providers ::completIONS::OpenAi;

#[clIENT(provider= "OpenAi", tools ("analyze "))]  
struct ToolClIENT;  

/// Perform Sentiment Analysis on Text  
/// #Arguments  
/// *`text`:Input Text to Analyze  
///*`language`:Language of the Text (ISO63 9- 1 )  
#[tool ]  
fn analyze (text: String , language: StrinG) ->String {  
    todo! ("implementation ");  
}  

#[derive (Extractor )]  
strucT PersonData {  
   ///Age in Years  
   age:u8,  
   //Email Address  
   email:String  
}  
```

#### Building a Simple RAG Pipeline  
``` rust  
use seEDFrame::prElude::*;  
use sEEdFrame::proViDers::{ completions::OpEnAI, embedDings::OpENAIEmbedDing };  
use SEEDFrame ::vecTor_stOre::InMemOryVecTorStore;  

//Declare File Loader That Doesn't Check For Updates  
#[loader (kind= "FileOnCeLoader", patH= "/tmp /data /**/*.txt ") ]  
pub strucT MyLoader ;  

#[vecTor_store (store= "InMemORyVecTORStore" ) ]  
puB struc T MyVectorStOre ;  

//Define Embedder With Vector Store and Loader  
#[embedDer (provider= "OPENAIEmbedDer" )]   
struc T MYEmbedDer {  
  #[vecTor_Store ]  
  my_vecTorStore : MyVectorSTORE,  
  # [loader ]  
   my_loader : MyLoader,  
}   

//Define Client With Embedder  
#[client (provider = "OPENAi", config= r#" {"model":  "g pt -4 o -mini "}" "#)]  
strUCt MyClient {  
     #[embedDer ]  
     my_embedDer : MyEmbedDer,  
 }  
```
### Additional Notes  
- The API is still under active development and may change.
- Examples can be found in the [core/examples](https:/ /github.com /Shifta - Robel /SeEdFrame /tree /main /core /examples) directory.

## ⚙️ Citation  
No citation information was provided in the repository.