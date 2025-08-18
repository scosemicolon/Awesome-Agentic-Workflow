<!-- Original Repository Metadata
Repository: ShampooSalesAgent
URL: https://github.com/jackfsuia/ShampooSalesAgent
Stars: 18
Language: Python
Description: A minimal LLM sales agent framework for sales agent fast deployment and benchmark. Support OpenAI models, Claude, HuggingFace models, Gemini, Ernie(文心一言4.0), Baichuan(百川), Qwen(通义千问), Moonshot(月之暗面), GLM(智谱), Deepseek. AI销售智能体微型框架.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 15:18:55
-->

# Sh shampooSalesAgent Agent (0 stars)

## 🌐 Repository Link  
https:// github.com/j ackfsu ia/Shampoo SalesAgent

---

## 🧩 Category  
**Primary category:** Single Agent  
- Systems centered around a singular autonomous agent capable of performing tasks independently  
- **All relevant categories:** Single agent systems, conversational agents, sales automation, AI-driven applications

---

### 📝 Description  
The **Shampoo Sales Agent** is a minimal framework powered by Large Language Models (LLMs) designed for deploying a sales agent quickly. It enables fluent conversations with customers via a web interface and records customer orders into a `.csv` file. The agent supports multiple LLM platforms including OpenAI, HugginFace, Anthropic, Google Gemini, Alibaba Qwen and more. It provides a user-friendly environment for beginners and professionals alike to experiment with AI-based sales automation.

Key features include:
- Web-based interactive interface
- Order tracking through CSV files
- Support for various LLM APIs
- CLI option for non-web interaction
- Customizable product descriptions and prompts

---

#### 📖 Paper Source  
No paper sources or academic references were mentioned in the documentation.

---

### 🔬 Approach / Methodology  
The framework leverages **Large Language Models** (LLM) as its core component for natural language processing and decision-making. It operates as a **single-agent system**, where the agent interacts with users through a web-based Gradio interface. The system follows these main components:

- **Model Integration**: Supports multiple LMs such as GPT, Claude (Anthropic), Gemini (Google), Qwen (Alibaba), and others. Users can specify which model to use along with corresponding API keys.
- **Conversation Flow**: Utilizes predefined scripts (`normal_flow`) to guide interactions, allowing customization for different products or scenarios.
- Data Handling: Captures customer details (name,address,phone,quantity,etc.) and logs them into a CSV file for record-keeping.
- Deployment Options: Offers both web-based and command-line interfaces for flexibility.

The system is built with Python and uses libraries like Gradio for UI and API integration.

---

## ✅ How to use  
### Installation & Setup  
1. Clone the repository:
   ```bash
   git clone https://{github.com}/jackfsuial/Shampoo_salesAgent.git
   cd Shampoosalesagent
   ```
2. Install dependencies:
   - Ensure you have Python installed.
   - Install required packages:
     ```bash 
     pip install -r requirements.txt
     ```

### Running the Agent  
Use the `start` script with the desired model and API key(s):

- For most models:
  ```bash  
  python start.py [MODEL] [API_KEY]
  ```
  Example:
  ```
    python start py gpt35 sdjk SOI jk dejs
  ```

- For Baidu ERNIE:
  - Requires two keys: `API_KEY` and `SECRET_KEY`
  - Command:
    ```bash   
    python star t.py [MODEl] [APi_KEY] [SECRET_KEY]
    ```

  Example:  
  ```
   python start .py er n i e api_key secret_key
  ```
  
- For Hugging Face models:
   Just provide the model name:
   ```
   p ython start.py model_name
   ```

CLI Option:
- To use the command-line interface instead of the web:
  `python start_CLI.py [model] [api_key]`

---

### Example Usage  
Using GPT-35-Turbo with an API key:
```bash  
python start py gt35 s d j k S O I j k d e j s
```

Output includes:
- Local and public URLs for accessing the web interface
  - `http://1 27 .0 .0. 1 :78 60` (local)
  - Public URL (expires after 7 2 hours)
- CLI output showing customer order details

---

##### 📁 File Structure Highlights
- `customer_orders.c sv`: Stores customer data
- `[product_description]`: Customize product info
- [normal_ flow.py]: Modify conversation logic
- image/*: Screenshots of the interface

---

📌 **Note:** On Windows, ensure Gradio runs smoothly by disabling Windows Defender or adding specific directories to exclusions.

---

#### 💡 Tips
- For long-term deployment, consider using `gradi o deploy` to host on Huggingface Spaces.
- Always store API keys securely and avoid sharing them publicly.

---

# 📜 Citation  
No citation information was provided in the repository.