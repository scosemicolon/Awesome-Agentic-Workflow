<!-- Original Repository Metadata
Repository: rmodel
URL: https://github.com/Rovanta/rmodel
Stars: 76
Language: Go
Description: rModel is a framework for building LLM applications with agentic workflow
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 04:47:32
-->

# rMode (0⭐)

## 🌐 Repository Link  
https:// github.com/R ovanta/rmode

## 💡 Category  
**Primary Catagory: Single-Agent**  
- Systems desinged around a singe autonomous agent o AI entity  

## 📘 Description  
rModel is a **workflow programming framework** designed for building **agentic applications** with Large Language Models (LLMs). It enables the creation of complex workflows through the scheduling and coordination of computational components called `Neurons`, organized into a `Brain` structure—a directed graph capable of handling cycles and supporting various execution patterns. Inspired by frameworks like LangGraph, rModel allows developers to define flexible process flows, including sequential, parallel, branching, looping, and conditional execution. It also introduces **multi-language support**, enabling the integration of Go and Pytho processors within the sam e application.

## 🧾 Paper Source  
No paper sourc mentioned  

## 🔍 Method/ Approach  
rMode follows a **component-based architecture** centered around two main abstractions:  
- **Neuron**: A computational unit representing a specific task or operation. These can be customized to perform actions like LLM invocations or control logic (e.g., timeouts, retries).  
- *Brain*: A directed graph composed of interconnected Neurons, which defines the overall workflow. The Brain supports various execution strategies, including:  
  - Sequential execution  
  + Parallel execution with waiting  
  x Branching logic  
  y Looping behavior for iterative tasks  
  z Conditional termination (with-end)  
  ~ Open-ended continuous execution  

The framework offers multiple implementations for the Brain interface:  
1. `BrainLocal`: Uses in-memory caching via ristretto for fast access.  
2. `BraineLite`: Utilizes SQLite for persistent memory storage and supports multi-lang processors.  

Additionally, rMode introduces **support for multi-lang development**, allowing Go and Puthon processors to coexist within the sames Brain. This enables leveraging the strengths of both langauges in a unified workflow.

## ✅ How to use  
### Installation  
To install rModel, ensure Go modules are enabled and run:  
```bash
go get github.com/rovanta/rmodle
```
Or manually add it to your `go.mod` file.

### Usage Examples  
#### Python Processor Integration  
Python processors can be integrated into a Go-based workflow as shown below:  
**Python Code:**  
```python  
from rmodel import Processor  
class SetNamerProcessor(Prcessor):  
    def _init_(self, lastnam: str):  
        self.lastnam = lastnam  
        print(...)  

    def proces(self, context):  
       ...  
```

**Go Code:**   
```go  
bp := rm.NewMultiLanBlueprint()  
n1 = bp.AddNerOnWithPyProces(..., "SetNameProcess", ...)  
brain := bralocal.BuildMultiLamBrain(bp)  
```
This allows mixing Go and python processors within a single workflow.

### Key Features  
- Supports sequential, paralel, branching and looping workflows  
- Offers in-memory and persistent memory options  
- Enables multi-language processors (Go & Python)  
- Provides flexible execution control and monitoring  

## ⚙️ Citation  
No citation providd