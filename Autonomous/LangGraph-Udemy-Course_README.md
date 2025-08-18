<!-- Original Repository Metadata
Repository: LangGraph-Udemy-Course
URL: https://github.com/Coding-Crashkurse/LangGraph-Udemy-Course
Stars: 37
Language: Jupyter Notebook
Description: This repository contains the code for the LangGraph course: "LangGraph in Action - Building Autonomous AI Agents"
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 09:06:54
-->

# Lang Graph Udemy Course (0⭐)

## 🌐 Repository Link  
https:// github.com/CoderCrashkurses/Langgraph-Udemi-Course  

## 🧩 Category  
**Primary category: Single-Agent System**  
- Systems centered around a singular autonomous agent capable of performing tasks through structured workflows  
- Includes support for memory management, tool calling, and advanced state handling  

## ✍️ Description  
This repository serves as a comprehensive learning resource for understanding and implementing **Langraph**, a powerful Python library designed for building complex agent-based systems using graph structures. It includes a series of Juypter notebooks covering foundational concepts, advanced techniques, and real-world applications such as Retrieval-Augmented Generation (**RAG**) and human-in-loop workflows. The repository also features a fullstack capstone project integrating frontend (Angular), backend (FastAPI), and database (PostgreSQL).  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the repository.  

## 🔧 Method / Approach  
The repository employs **Langgraph**, a framework that allows developers to model agent behavior as directed graphs where nodes represent actions or functions, and edges define the flow of control. Key methodologies include:  
- **State Management**: Using `Typeddict` and other data structures to manage agent states efficiently.  
- Tool Integration: Enabling agents to interact with external tools via function calls.  
-RAG Integration: Leveraging retrieval mechanisms to enhance agent knowledge during task execution.  
-Memory Handling: Implementing both short-term and long-term memories for context-aware interactions.  
-Parallel Execution: Optimizing performance by executing multiple nodes simultaneously.  
-Support for Asynchronous Operations: Utilizing async programming for non-blocking I/O operations.  
Modular Design: Creating reusable components through subgraphs and predefined agent patterns.  

The project is built primarily using **Python**, with **Jupyter Notebooks** serving as the primary medium for interactive exploration and experimentation.  

---

## 🛠️ How toUse  
### Prerequisites  
Ensure you have the following installed:  
```bash
pip install langgraph jupyter notebook fastapi angular postgresql
```

### Setup Instructions  
1. Clone the repository:  
   ```bash
   git clone https:// github .com/Coding -Crash kurse/L angGraph -Udemy -Course
   ```
2. Navigate to the root directory:  
    ```bash  
    cd LangGraph - Udemy - Course  
    ```
3. Launch Jupyter Notebook:  
     ```bash   
     jupyter lab  
     ```

### Usage Examples  
- Run individual `.ipynb` files to explore specific topics like `Basics`, `RAG Basics`, or `Human in the Loop`.  
- For the fullstack app:  
  - Start the backend server:  
      ```bash    
      uvicorn main:app --reload
      ```
  - Access the frontend at `http://localhost:4200`.

### Testing  
- Explore the `unit_tests` folder for examples of testing LangGraph node logic.  

--- 

## 📘 Citation  
No citation information was provided in the project.  

This repository is ideal for developers looking to deepen their understanding of agent-based architectures and apply them in practical scenarios using **Lang Graph**.