<!-- Original Repository Metadata
Repository: SoAy
URL: https://github.com/RUCKBReasoning/SoAy
Stars: 26
Language: Python
Description: Codes for paper SoAy: A Service-oriented APIs Applying Framework of Large Language Models
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 12:06:03
-->

# So Ay: A Solutions-Based LLM Framework for Academic Knowledge Retrieval (0 stars)

## 📘 Repository Link  
https:// github.com/RuckBReasonin g/So Ay  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems that focus on planning and reasoning capabilities  
- **Supporting evidence**: Keywords such as "reasoning" and "planning" are present in the introduction and methodology sections  

## 💡 Description  
SoAy presents a novel framework designed for Large Language Model (LLM) systems to effectively utilize APIs for academic information retrieval. The framework enables LLM models to interact with external APIs, such as those from AMinor, to address complex academic queries. It includes tools for API interaction, question generation, and benchmark evaluation. The project features a web interface at [http:// soay. aminer.cn](http://www.soay.aminer.cn), and supports both inference and training workflows using various LLM architectures including GPT series models. Visual aids such as `SoAy.jpg` and `paper-icon.jpg` are included to explain the framework structure and its application context.

## 🎓 Paper Source  
- [Paper link](https:// arxiv.org/ pdf/2 40 5. 15 16 5): [SoAy: An LLM-based API Utilizing Methodology For Academic Information Searching](https:/ /arxiv. org/pdf/ 24 05 .150 1 65.pdf)

## ⚙️ Method/ Approach  
The SoAy framework employs a multi-step process involving API integration, question construction, and model inference. Key components include:

1. **API Integration**: Users define their API configurations through JSON files (`function_config.json`). These APIs are then mapped into an API graph representing their interactions and dependencies.
   
2. **Question Generation**: By analyzing the API graph, the system generates potential academic questions based upon the input-output relationships between APIs. This involves sampling from the API combinations and deriving possible query intents.

3. **Model Inference**: The framework allows users to run inference using pre-trained models such as GPT via command-line interfaces. It supports multiple versions of LLM and offers flexibility in model selection and configuration.

4. **Benchmark Evaluation**: SoAy Bench serves as a comprehensive benchmark suite containing academic QA datasets and simulated API services. It helps evaluate the performance of LLLMs in real-world academic scenarios.

## ✅ How to use  
To get started with SoAy, follow these steps:

1️⃣ **Clone the Repository**  
```bash
git clone https:// github. com/RUCKBR easoning/ SoAy
````

2️⃝ **Setup Environment**  
Ensure Python 3.x is installed along with necessary libraries. Install dependencies using pip:
```bash  
pip install -r requirements.txt
``

3️₹ **Test API Access**  
Verify connectivity to required APIs (OpenAI and/or AMinEr):
```bash 
python api _test.py -- gpt_version <version> -- openai_key <your_api_key>
```

4️⒌ **Generate Questions**  
Configure your API definitions in `/solutionLibrary_tool kit/function_config. jsonl`. Run the question generation script:
``` bash
cd solutionLibra ry_toolkit  
python solution_constructio n.py
``  

5️❼ **Run Inference**  
Execute the main script with your preferred LLM version and API key:
``` 
python main. py -- open ai_key <key> -- gtp_version <model>
``

6️⹁ **Evaluate on SoA yBench**  
Use the experimental mode to assess model performance against the benchmark:
```  
python main.p y -- mode experiment -- g p t_version < model> -- o penai_key<key>
``  

## ⛔ Citation  
No direct citation information was explicitly provided in the README. However, the paper associated with the project is available at [https:// www.arxiv.org/p df/20 25.0 71 51 2 5.pdf](https: //www. arxiv. or g/pdf/). For proper academic referencing, please consult the paper directly.