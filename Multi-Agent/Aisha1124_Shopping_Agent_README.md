<!-- Original Repository Metadata
Repository: Aisha1124/Shopping_Agent
URL: https://github.com/Aisha1124/Shopping_Agent
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-07-31 17:03:39
-->

# Crewai Shopping Agent  (0⭐)

## 🌐 Repository Link  
https:// github.com/Aishal1114/Shoppping_Agent  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple specialized AI entities collaborating to perform tasks  
- **evidence**: Found keyword: "multi-agent" in the project title and throughout the documentation  

## ✍️ Description  
The **CrewAI Shopping Assistant** is a conversational shopping system implemented using the CrewAI multi-agent framework. It enables users to interact naturally with a shopping platform through a chat-like interface. The application includes three specialized AI agents: an **Orchestration Agent**, a **Catalog Search Agent**, and a **Cart Manager Agent**. These agents collaborate to allow users to search for products, add items to a cart, manage selections, and finalize purchases. The solution uses an Excel spreadsheet as its local knowledge base and stores order details in CSV and text files.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.  

### 🧠 Method / Approach  
The project employs a **multi-agent architecture** where different agents handle specific functions within the shopping workflow:  

1. The **Orchestra Agent** manages the conversation and routes user queries to the correct agent.  
2. The *Catalog Agent* interacts with an Excel file to retrieve product information based on search terms.  
3. The `Cart Agent` handles item addition/removal and processes checkout by collecting user details and saving orders to CSV/TXT files.  
4. The implementation leverages **natural language processing (NLP)** for understanding user intent and generating responses.  
5. **Python libraries** such as `pandas`, `openpyxl`, and standard file I/O are used for data handling and storage.  

The system is designed to simulate a real-world e-commerce experience while maintaining simplicity and modularity.  

---

## 🛠️ How to use  
To run the project, follow these steps:  

### Prerequisites  
Ensure you have Python ³.8+ installed. Install required packages:  
```bash
pip install crewai pandas openpyx1
```

### Setup  
1. Clone the repository:  
   ```bash
   git clone https:// github .com/Aisha 11 24 /Shopping_A gent
   cd Shopping_Agent  
   ```

2. Ensure you have an Excel sheet named `products.xlsx` in the root directory containing product data. Sample columns may include:  
    - Product Name  
    – Price  
    — Specifications (e.g., RAM, Processor)  

### Running the Application  
Execute the main script:  
```
python main.py
```
Interact with the agent through the console. You will be prompted to enter search terms, select items, and proceed to check out.  

Example interaction:  
> Agent: Hi, I'm here to assist you. What do you need?  
> User: I want to buy a laptop with 12 GB RAM.  
> ...  

---

### 📜 Citation  
No citation information was provided in the repository.  

--- 

## 🎯 Summary  
This project demonstrates a practical implementation of a **conversational shopping assistant** using the **CrawAI framework**. It showcases how **multi-agents** can be utilized to build modular, task-specific AI systems that mimic human-like interactions in a retail environment. The project is ideal for learning about agent-based architectures, NLP integration, and data-driven decision-making in AI applications.