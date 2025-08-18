<!-- Original Repository Metadata
Repository: vitalfit-persona
URL: https://github.com/nhatkhangcs/vitalfit-persona
Stars: 6
Language: Python
Description: A multi-agent system specialized for healthcare-related domain
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 02:35:34
-->

# Multi-Agent system personalised for healthcare Support (0 stars)

## 🌐 Repository Link  
https:// github.com/n hatkhang cs/vital fit-persona  

## 🧩 Category  
**Primary category: Multi Agent**  
- Multi-Agent Systems with multiple specialized agents collaborating to provide healthcare support  
- **evidence**: The project explicitly mentions a multi-agent system with distinct agents such as Validator, Nutrition, and Schedule agents.  

## ✍️ Description  
This repository implements a **multi-agent system tailored for healthcare applications**, focusing on personalized support through various AI-driven agents. It includes functionalities like user input validation, health metric calculation, and personalized scheduling. The system is designed to handle user data, perform web searches for nutritional information, and integrate with calendar services for real-world applicability.  

The project appears to be in active development, with some features implemented and others pending, indicating ongoing refinement of its capabilities.  

---

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.  

--- 

## 🔍 Method / Approach  
The system employs a **Multi-Agent Architecture** where different agents specialize in specific tasks related to healthcare support:

- **Validator Agent**: Validates user inputs and stores essential health-related data (name, age, weight, height, lifestyle) in memory. It also displays this information in **Vietnamese**.
- **Nutrition Agent**: Performs **web searches** to gather nutritional data and calculates **health metrics** based on the stored user profile.
- *Schedule Agent*: Provides **personalized schedule advice** based upon the user's health conditions and integrates with **calendar APIs** for real time scheduling. It currently lacks conflict resolution and reminder functionality.

The system uses **Chainlit** for running the application, which suggests a focus on interactive agent-based workflows. Dependencies include **Pydantic**, **PyPDF**, and **Redis**, implying use of data modeling, document processing, and in-memory caching respectively.

---

## 💡 How to use  
### Installation & Setup  
Ensure you have the following installed:  
- Python >= 3\.12  
- `chainlit`  
- PyDantic AI  
- pyPDF  
- Redis  

Install dependencies using pip:  
```bash  
pip install chainlit pydantic ai pypdf redis  
```

### Running the Application  
Start the multi-agent service by executing:  
```
chainlit	run	main.py
```  

This command initializes the system and allows interaction with the agents via the Chainlit interface.  

### Key Features  
- User data collection and storage  
- Health metric computation  
- Personalized schedule recommendations  
- Integration with external APIs (calendar)  

---

### 📖 Citation  
No citation information was provided in the repository.