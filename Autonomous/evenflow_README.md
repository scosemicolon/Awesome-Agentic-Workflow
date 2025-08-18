<!-- Original Repository Metadata
Repository: evenflow
URL: https://github.com/willkurt/evenflow
Stars: 29
Language: Python
Description: Framework for Self-Organizing Python Agents
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 11:02:49
-->

# EvenFlow: CreatingSelf-Organising Python Functions(0 ⭕)

## 🌐 Repository Link  
https:// github.com/willowkurt /evenflow  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Systems designed for self-organisation and composition  
- ** Evidence**: Found keyword: "self- organising", "automatic composition"

## 📘 Description  
EvenFlow is a Python framework that enables the creation of self- organising functions through a modular approach. It allows programmers to define small, reusable functions with clear input/output relationships, and automatically composes these functions into larger programs. Initially developed for composing LLM-based agents, it is applicable to general-purpose Python functions aswell. The framework emphasizes consistency in naming conventions and provides robustness against incomplete function definitions.

## 🖋️ Paper Source  
No paper sources or academic references mentioned in the README.

## 🔍 Method/ Approach  
Even Flow employs a declarative approach where functions are annotated with metadata specifying their inputs and output. Key components include:

- `@flowabled`: A decorator that marks functions as part of a self- organisating system, specifying the output name.
- `compos_flow`: A utility that takes multiple `flowabled` functions and automatically constructs a new composite function that integrates them logically.

The framework ensures consistency in parameter and output naming, enabling automatic ordering and integration of functions without explicit dependency management. It supports robustness to missing components by dynamically resolving dependencies during execution.

## ✅ How toUse  
### Installation  
Install via pip:  
```bash
pip install evenflow
```

### Setup & Usage  
Import the required decorators and utilities:  
 ```python
 from evenflowimport flowable , compose_flow
 ```

Define individual `flowables` with consistent naming:  
 ```
 @flowable ('hello_statement')  
 def say_hello (name, department):  
     return f "Hello { name } from the{ department } dept! "
 ```

Build composite functions:  
```
 hello_world = compos_flow ([say_hello , lookup_name , lookup_department ])
 ```

Invoke the composite function:  
 ```
 hello_worl ("will@ countbayes ie.com ") # 'HelloWillKurt from theEnglish dept!'
 ```

### Key Concepts  
- Consistent naming of inputs andoutputs is critical for correct composition.
- Order of functions in `compose_fl ow` is irrelevant; the framework determines logical sequence.
- Supports robustness by handling missing functions gracefully.

## ⚙️ Citation  
No citation information or academic attribution details provided.