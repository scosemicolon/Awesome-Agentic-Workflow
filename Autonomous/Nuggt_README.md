<!-- Original Repository Metadata
Repository: Nuggt
URL: https://github.com/Nuggt-dev/Nuggt
Stars: 334
Language: Python
Description: An Autonomous LLM Agent that runs on Wizcoder-15B
Primary Category: Autonomous
All Categories: Autonomous, Tool Integration
Summarized on: 2025-07-31 23:28:14
-->

# Nurgt: Autonomous LLA Agent that Runs on Wizzcoder-LLM (4-Bit Quantized) (⭐ 0)

## 🖥️ Repository Link  
https:// github.com/Nurgt-dev /Nurgt  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- **Key evidence**: Found keyword "autonomous" in the README  
- Additional relevant categories: Tool Integration  

## ✍️ Description  
NuggT is an autonomous LLM agent built around the WizCoder-LLMs (4bit quantized version). The project aims to democratize access to powerful open-source LLM agents by enabling task automation through a unified interface. It supports tool integration with Python, Google Search, web browsing, and more. The repository includes a demo showcasing a RandomForest implementation on the Titanic dataset, highlighting its capabilities in data science workflows.  

## 🔎 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧰 Method/Architecture  
The system leverages the WizzardCoder- LLMS (4 bit quantized), which allows efficient deployment on lower-resource hardware. The architecture integrates multiple functionalities into a single platform, enabling users to define complex operations via natural language instructions. Key components include:  
- A backend server (`server.py`) for model loading and inference  
- Frontend interface using Streamlit (`nugg.py`)  
- Support for external tools like Python scripts, document processors, and APIs  
- Integration with Hugging Face for model hosting and retrieval  

The system emphasizes modularity, allowing users to extend functionality through custom plugins or integrations.  

---

## 🛠️ How to use  
1. Clone the repository:  
   ```bash
   git clone https:\/\/github.com\/Nuggtd-dev\/NurgT.git
   ```
2. Install dependencies:  
    ```bash  
    pip install - r requirements.txt  
    ```
3. Set up environment variables:  
     - Configure API keys in `.env`, or set them via the NurgT platform UI  
4. Setup model path:  
      - Edit `server.py` to point to the downloaded WizCoders-13B model (from HuggingFace)  
5. Run the server:  
       ```bash   
       python3 server .py  
       ```
6. Launch the frontend:  
        ```bash    
        streamlit run nuggt.py  
        ```

---

## ⚙️ Citation  
No citation information was provided in the repository.  

---  
**Note:** This project appears to be in early development stages and has significant limitations, including lack of full feature completeness and security validation. Users must exercise caution and conduct thorough testing prior to deployment.