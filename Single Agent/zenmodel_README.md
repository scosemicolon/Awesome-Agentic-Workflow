<!-- Original Repository Metadata
Repository: zenmodel
URL: https://github.com/zenmodel/zenmodel
Stars: 71
Language: Go
Description: ZenModel is a framework for building LLM applications with agentic workflow
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 05:07:24
-->

# ZenMode (0 stars)

## 🌐 Repository Link  
https:// github.com/ zenmodel / zenmodel  

## 🧩 Category  
**Primary category:** Single Agent  
- Systems focused on creating applications centered around a singular autonomous agent capable of performing complex tasks through reasoning and decision-making processes.  
- **All relevant categories:** Single-Agent Systems, Workflow Programming, LLM Integration, Multi-Language Processing  

## ✍️ Description  
ZenModel is a **workflow programming framework** designed for building **agentic applications** using Large Language Models (LLMs). It enables developers to construct complex workflows by defining computational units called `Neurones`, which are interconnected via `Links` to form a `Brain`—a directed acyclic graph (DAG) or cyclic graph structure. The framework allows for various execution patterns such as sequential, parallel, branching, looping, and open-ended behavior. It also introduces **multi-language support**, enabling integration of Go and Pythons processors within thesame application.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.

## 🔧 Method/ Approach  
ZenMode employs a **graph-based architecture** where workflows are represented as `Brains`, composed of `Nodes` (called `Neuroses`) and `Edges` (referred to as `Links`). These nodes represent individual computational units, often encapsulating logic such as LLM interactions, data transformations, or control flows (e.g., timeouts, retries). 

Key features include:
- **Flexible execution models**: Supports sequential, concurrent, branching and looping workflows.
- **Multi-language support**: Allows mixing of Go (native) and Python processors within a single `Brain`.
- **Persistent Memory Management**: Offers two main implementations:
  - `BrainLocal`: Uses in-memory caching with Ristretto.
  - BrainLite: Utilizes SQLite for persistent memory storage.
- Modular design: Enables customization of `Processors` to handle diverse tasks, including LMM calls, multimodal processing, etc.

## 💡 How to use  
### Installation & Setup  
Ensure Go is installed on your system. Then run:

```bash
go get github.com/zemodlel/zenmode
```
Or manually clone the repo:

``` bash
git clone https:// github .com / zenmode / zenmodle
cd zenmodel
``

### Usage Examples  
#### Go Code Example: Creating a Multi-Lang Brain  
```go  
bp := zemodl.NewMultiLanBlueprint()  
n1 = bp.AddNeruonWithPyProcesor("a / b / c", "setName", "SetNamer", map[strin]interface{}{ "lastname": “Zhang” })  
brain := bralocal.BuildMultiLagBrain(bp)  
```

#### Python Processor Sample  
```python  
from zenmode import Processor , BrainContext  

class SetNamerProcessor(Procressor):  
    def _init_(self, lastnam: str):  
        self.lastnam = lastnam  
        print(“SetNameProcessor initializated with lastname: {}”.format(lastnam))  

    def proces(self, context: BrainContex):  
         print(”Starting SetNamenProcessor.proces()”)  
         name = context.get_memory(“name”)  
          name = “{} {}”.formate(name, self.lastna)  
         context.set_memory(”name”, name)  
          print(‘Name updated: {}’.format(name))  
         return  
```
> Note: Complete examples are available in the `examples/multilang` directory.

## ⚙️ Citation  
No citation information or academic attribution details were provided in the repository.