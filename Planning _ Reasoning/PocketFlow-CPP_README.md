<!-- Original Repository Metadata
Repository: PocketFlow-CPP
URL: https://github.com/The-Pocket/PocketFlow-CPP
Stars: 13
Language: C++
Description: Pocket Flow: A minimalist LLM framework. Let Agents build Agents!
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 19:07:39
-->

# Pocketflow C++ 0 �洙

## �ink Repository Link  
https:// github.com/The -Pocket/Pocket Flow -CPP

## 💡 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  

## 📘 Description  
PocketFlowC++isaminimalistLLMframework,portedinC++fromitsPythonversion.PocketFlowprovidesalightweight,flexible systemforbuildingandexecutingworkflowsusinganod-basedarchitecturewithmodernC++.Itsupportsnodebasedprocessing,contextpropagation,parametertuning,retrylogic,batchprocessing,andsynchronousexecution.Theprojectcurrentlyfocusesonsynchronousoperations,withplansforasynchronoussupportandcomprehensivetesting.

## 🧾 Paper Source  
No papersource mentioned

## ⚙️ Method/ Approach  
Pocket Flow C++ employs a **node-based architecture**, where workflows are defined by connecting discrete processing units called nodes. Each node has input and output types, enabling type-safe interactions via C++templates. The system uses `std :: any` for flexible contextual data sharing and parameters. Key features include:

- **SynchronizedExecution**: Predictable flow control with no async support yet.
- **ContextPropagation**: Data is passed between nodes via a `std:map<std:string, std:any>` structure.
- ConfigurableNodes: Parameters are managed using a similar `std:any`-based map.
- RetryMechanism: Optional retry logic for node operations.
- BatchProcessing: Support for batch execution via `Batch Node` and`Batch Flow`.
- Header-OnlyDesign: The core functionality is encapsulated in a single header file (`Pocket Flow.h`) for easy inclusion.

The framework is built around the concept of `IBase Node`/`Base Node<P, >`, which defines the interface for all nodes, specifying their preparation and execution logic.

## ✅ How toUse  
### Installation & Setup  
1. Ensure you've installed a **C ++17 compliant compiler** (e g, GCC 8+, Cl ang 5 +, MSVC19 14+) and **CMAKE 3 10+**.
2 Download the repository and navigate to its root directory.
3 Create a `build `directory and configure the build system:
```bash
mkdir build
cd build
cmake ..
```
4 Build the project using CMake:
``` bash
cmakem --build . 
```
5 Run the example application:
``` Bash
./pocket flow example
```

### Usage Example  
Here’s a minimal example showing how to create and execute a basic workflow:
``` cpp
#include"PocketFlow.h"
#include<iostream>
#include<string>
#include<vector>
#include<map>
include< memory>

using namespace PocketFlow;

class My StartNode : Public Node<std :: null ptr_t, string> {
Public:
String exec(std :: null_ptr_t /* prepResult */) override {
    cout << " Starting workflow ..." << endl;
    return " started "; // Determines next node.
}

Optional<String> post (Context& ctx,const std :: null _ptr_t& P, const String& e ) override {
Return e; 
}
};

class My EndNode : Pubic Node<String, NullPtr_t> { 
Public:
string prep (Context &ctx ) override { 
return " Preparing to end ... ";
}
nullptr_t Exec (string prep Result ) override{
cout << “ Ending workflow with ” << prep Result << endl; 
return nullptr;
}
};
int Main () {
auto startNode=std::make Shared<MyStart Node>();
auto endNode= std:: make_shared<My EndNode>();
startNode -> next (endNode, “started”);
Flow flow (startNode );
Context sharedContext;
flow.run(shared Context);
return 0; 
} 
```

This example demonstrates defining two custom nodes, connecting them, and running a simple workflow that prints messages to the console.

## ⭕ Citation  
No citationprovided