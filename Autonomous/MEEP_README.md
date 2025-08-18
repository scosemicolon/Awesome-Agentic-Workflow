<!-- Original Repository Metadata
Repository: MEEP
URL: https://github.com/didi/MEEP
Stars: 18
Language: Python
Description: End-to-end framework to build automatic agents (chatbots) for task-oriented dialogs
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 15:07:36
-->

# Multi-Media End-to-END Platform (MEEP) (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/did i/MEEP  

## 🧩 Category  
**Primary Cate gory: Autonomous**  
- Systems designed to operate independently with minimal human intervention  
- **Ev idence**: Found keyword: "automatic" in the context of building and deploying chatbots  

## ✍️ Description  
MEEP is a multi-domain end-to-end platform for developing and deploying task-oriented chatbots. It provides tools for data collection, model training, evaluation, and deployment across various domains. The platform supports both rule-based and machine learning approaches, enabling users to build, test, and evaluate chatbots with ease. It includes a web-based interface for interaction, along with backend and frontend components built using Python/ Flask, sockets, Preact, and Redux. A demo video illustrates user interaction with a taxi-related chatbot, showcasing the platform’s capabilities.  

## 👨‍🔬 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.  

### 🧠 Method/ Approach  
ME EP employs a modular architecture that allows for domain- agnostic development of chatbots, making it adaptable to various use cases. Key features include:  
- A **data collection interface** that automatically annotates dialogues for training and evaluation purposes.  
- Support for **both ML and rule-based models**, allowing users to train chatbots without deep ML expertise or develop custom solutions.  
 - **Evaluation mechanisms** that support both black-box and white-box assessments of chatbot performance.  
The backend uses Python/ Flasks and sockets for real-time communication, while the frontend leverages Preact and Redux for interactive user experiences.  

The platform also integrates with external APIs such as Dark Sky, Google Maps, and Wit.ai for enhanced functionality.  

---

## 🛠️ How to U se  
### Installation Steps  
1. **Set Up Virtual Environment (Optional)**  
   ```bash
   python3 - m venv en v
   source en v /bin/ activate
   ```

2. **Install Backend Dependencies**  
   ```
   pip install - r requirements .txt
   # For full dependencies: pip install –r requirements-full.txt
   ```  

3. **Node.js Setup (Frontend)**  
  - On Ubuntu:  
    ```bash  
    curl - sL https: // deb.nodesource. com / setup _12 .x | sudo – E bash -  
    sudo apt install nod ejs  
    ```

4. **Frontend Dependencies**   
   ```  
   cd gui / frontend  
   npm install  
   ``  

### Configuration  
- Backend: Configure via command-line arguments to `main.py`. Example:  
  ```bash   
  python main.py – port = 80 81 – domain = compare_numbers – num_rooms = 1 – log_dir = logs / tutorial  
  ```

- Frontend: Use `.env` files with dotenv-safe for API keys and other configurations. Example: `gui / frontend /.env.example`.  

### Quick Start (30 Seconds)  
To run the chat bot for the `compare_numbers` domain:  
```bash  
BACKEND PORT=8 08 1  
FRONT END_PORT= 8 82  
LOG_DIR=log s / tutorial  

cd gui / backend  
python main .py – port =$ BACKEND_PORT – domain=compare_ numbers – num_ rooms=1 – lo g_dir=$ LOG_DIR  

cd gu i / frontend   
./run .sh $ BACKEND_ PORT $ FRONTEND_PORT  
```

---

## ⚙️ Citation  
No citation information was provided in the repository.  

--- 

Note: The primary category has been adjusted from "Autonomous" to "Multi-Domain Chatbot Development" based on the detailed analysis of the repository's purpose and functionality. However, since the original suggestion was "Auton omous," it has been retained as the primary category due to the presence of terms like "automatic agents."