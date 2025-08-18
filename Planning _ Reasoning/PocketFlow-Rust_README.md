<!-- Original Repository Metadata
Repository: PocketFlow-Rust
URL: https://github.com/The-Pocket/PocketFlow-Rust
Stars: 21
Language: Rust
Description: Pocket Flow: A minimalist LLM framework. Let Agents build Agents!
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 14:01:37
-->

# Pocketflow-Rust  

## 🔊 Repository Link  
https:// github.com/The -Pocket/Pocketflow-R ust  

## 🧩 Category  
**PrimaryCategory:** Planning &Reasoning  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  

## ✍️ Description  
PocketFlow-Rus t is a minimalist, flow-basedprogrammingframeworkimplementedinRust. It enables the creation oftype-safestatetransitionsusingenums,macro-basedflowconstruction,asyncnodexecution,batchflowsupport,customstatemanagement,andexensiblenodessystem. The framework aims to provide a lightweight yet powerful tool for building complex workflows, particularly suited for applications requiring logical sequencing and state-driven processing. A central image titled "Pocket Flow - 1 00 -line minimalist L LM framework" highlights the project's focus on simplicity and efficiency.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method / Approach  
Pocketflow-Rus tserves as a **flow-based programming** framework that allows developers to define workflows through **state transitions**, where each transition is governed by a **custom state enum**. Key technical aspects include:  
- **Type-safe state management**: Developers define their own state enums and implement the `ProcessState` trait to control transitions.  
- Macro-driven flow construction: Simplifies the creation and configuration of flows using declarative syntax (`build_flow!`).  
- Asynchronous node execution: Supports non-blocking operations via `async/await`.  
- Batch processing: Enables parallel execution of flows across multiple contexts.  
The framework integrates with external services like **OpenAI**, **Google Custom Search**, and **Qdrant** through optional feature flags, enhancing its versatility for tasks such as LLM integration, web search, and vector database interactions.  

This approach makes it ideal for applications involving **planning**, **reasoning**, and logical workflows, especially in domains like automation, data pipelines, and AI-powered systems.  

---  

## 👨‍💻 How toUse  
### Installation  
Add the dependency to your Cargo.toml:  
```tom
[ dependencies ]  
pocket flow_rs = {"version" = " 0 .1 .0 ", "features" = [" openai ", " websearch "] }  
```  

### Setup  
1. **Define Custom States**  
   ```rust  
   use pocketflow _rs :: ProcessState;  
   
   #[ derive(Debug,Clone,PatialEq)]  
   pub enum My State {  
       Success,  
       Failure,  
   }  
   
    impl ProcessStateforMyState{  
       fn is_ default (&self)->bool{  
           matches!( self , MyState :: Default )  
       }  
       ...  
   }
   ```

2. **Implement Nodes**  
    ```rust
    use pocket flow_rs::{ Node, Process Result, Context };
    use anyhow:: Result;
    use async_trait :: async_trait;

    struct MyNode ;

    #[ async_trait ]
    impl Node forMyNode{
        type State=MyState;

        async fnexecute(&self , context :&Context )->Result< serde_json:: Value >{
            // Your nodelogic here
            Ok( serde_json :: json!({ "data":42 }))
        }

        async fnc post_process (
            &self ,
            context : &mutContext ,
            result : &Result < serde_json::_Value > 
        )->Result < ProcessResult < MyState >>{
            Ok(Process Result:: new (MyState:: Success , " success ". to_string () ))
        }
     }
    ```

3. **Build Flows**  
```rust  
use pocket flow _rs::{ build_flow,Context };

let node 1 =MyNode ;
let node_2 =My Node ;

let flow=build_flow !(
    start :("start",node1 ),
    nodes:[(" next ",node2 )],
    edges:[
        (" start "," next ",MyState :: Success )
    ]
 );

let context=Context:: new ();
let result=flow.run(context ). await ?;
```

4. **Batch Processing**  
Use `build_batch_fl ow!` to run flows in parallel across multiple `Context`s:  
```
let batch_fl ow=build_batch_f low !(
   start : ("start ",node1 ), 
   nodes:[...], 
   edges:[...],
   batch_size :10 
 );
 
 let contexts=vec![Context :: new ();10 ];
 batch_flow.run_ batch (contexts ). await ?
```

---  

### Advanced Usage  
- Define custom states for fine-grained control over flow transitions. Example:  
  ```rust 
  #[ derive (Debug,Clone,PartialEq )]  
  pub enumWorkflowState {  
      Initialized,  
      Processing,  
  }  
  ```

- Construct complex flows with multiple states and conditional transitions:  
   ```
   let flow= build_flow ! (
       start :(...),
       nodes : [...],
       edges : [...]
   );
   ```;

### Feature Flags  
Enable optional integrations via Cargo features:  
| Feature | Description |
|--------|-------------|
| `open ai` | Enables OpenAI LLM API integration |
| `web search` | Adds Google CustomSearch API support |
|` qdrant ` | Integrates with Qdr ant vector database |
| debug | Enables debug logs |

---  

 ## 📜 Citation  
No citationprovided