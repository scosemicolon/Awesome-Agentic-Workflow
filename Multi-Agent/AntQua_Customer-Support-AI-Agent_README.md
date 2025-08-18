<!-- Original Repository Metadata
Repository: AntQua/Customer-Support-AI-Agent
URL: https://github.com/AntQua/Customer-Support-AI-Agent
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Human-in-the-Loop
Summarized on: 2025-07-31 18:04:35
-->

# CustomerSupportAI Agent (1 ⭐)  

## �ink Repository Link  
https:// github.com/A ntQua /Customer-Support- AI-Agent  

## 🎯 Category  
**PrimaryCategory: Multi-Agents**  
- Multi-Agent Systems with multiple specialized AI agents collaborating to handle different aspects of customer support  
- ** Evidence:** Found keywords such as "Multi-Agent" and "sub-agents" in the README  
- Additional relevant categories: Human-in-The-Loop  

## ✍️ Description  
This project implements a **Python-based AI customer support assistant** that leverages **Langflow**, **Retrieved-AugmentedGeneration (RAG)**, **Multi-Agent Systems**, and **StreamLit** to deliver an interactive platform for managing customer inquiries. The tool supports functionalities like **order management**, **FAQ handling**, and automated **cancellation assistance** by utilizing AI-driven workflows. A **Live Demo** is available via Streamlit, showcasing the application's capabilities. The project includes a **LangFlows diagram** and configuration files for setting up the AI pipeline.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

---

## 🔍 Method/ Approach  
The system employs a **multi-agent architecture** where distinct AI agents are assigned specific roles, such as retrieving order details or answering FAQs using RAG techniques. The main components include:  

- **LangFLow**: Used to design and manage the AI workflow through a drag-and-drop interface.  
- RAG: Enables the AI to generate accurate responses by querying external documents (PDFs, databases).  
- StreamLit: Provides a user-facing interface for interacting with the AI agent.  
The backend uses **AstraDB** for vectorized data storage, allowing efficient retrieval of customer-related information.  

Key architectural elements include:  
- A modular structure with separate modules for order management and FAQ handling.  
-. Integration of **database querying** without requiring SQL knowledge.  
-- Interactive cancellation assistance powered by AI policy lookup.  

--- 

## 🖥️ How toUse  
To run the application, follow these steps:  

1. **Clone the repository**:  
   ```bash
   git clone https:// github .com /AntQua/ Customer-Support -AI-Agent
   ```

2. **Install dependencies**:  
    ```bash 
    pip install -r requirements.txt
    ```

3. **Run the application**:  
     ```bash  
     streamlit run main.py
     ```

4. **Access the Live Demo**:  
      Visit [CustomerSupportAIAgent](https :// antqua -customer -support -ai -agent -main -4rum gl .streamlit .app/) for an interactive experience.  

5. **Workflow Setup**:  
       - Open the `Resourses /Customer Support.json` file to configure the Langflow workflow.  
       -- Review the `LangFlow_workflow.jpg` image for visual representation of the AI process flow.  

6. **Data Preparation**:  
        Ensure the `data/ ` directory contains sample datasets for testing the system.  

For more detailed insights into the LangFlows workflow, refer to the included JSON file and accompanying image.  

-- 

## ✅ Citation  
No citation information was provided in the project documentation.