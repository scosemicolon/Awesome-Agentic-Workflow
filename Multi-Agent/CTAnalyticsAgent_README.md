<!-- Original Repository Metadata
Repository: CTAnalyticsAgent
URL: https://github.com/Wxysnx/CTAnalyticsAgent
Stars: 11
Language: Python
Description: It is an advanced medical CT image analysis system that uses a multi-agent collaborative framework and the latest AI technology to automatically analyze CT images, retrieve medical knowledge, and generate professional diagnostic reports.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 20:09:57
-->

# Medical_CT_Agent (0 stars)

## 🖼️ Repository Link  
https://www.github.com/WxySnx/CTAnalyticAgent

---

## 🧩 Category  
**Primary category:** Multi-Agent System  
**All relevant categories:**  
- Multi-Agent Systems  
- Medical Imaging Analysis  
- Natural Language Processing (NLP)  
- Computer Vision  
- Retrieval-Augmented Generation (RAG)  

---

## ✍️ Description  
The `CTAnalytics Agent` is an advanced medical CT image analysis system that leverages multi-agent collaboration frameworks and cutting-edge AI technologies to automatically analyze CT scans, retrieve medical knowledge, and generate professional diagnostic reports. The system integrates computer vision, natural language processing, and knowledge retrieval techniques to serve as an intelligent diagnostic assistant for radiologists. It features a modular architecture with specialized agents, including imaging analysts, medical researchers, and radiologists, working together to provide comprehensive insights into CT data.

---

## 🔍 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

---

### 🧰 Method / Approach  
The system employs a **multi-agent framework** built using **CrawAI**, where different roles such as **imaging analysts**, **medical researchers**, and **radiologists** collaborate to perform complex tasks. Key components include:

- **Multi-modal AI integration**: Combines **Biomedical CLIP** (a pre-trained multilingual model optimized for medical imaging) with **Langchain-based RAG** (Retrieval-Augment Generation) for knowledge retrieval.
- **Image preprocessing pipeline**: Utilizes **DICOMP handling** and **adaptive windowing algorithms** to enhance image quality and visibility of pathological features.
- A **vector database (Chroma DB)** enables efficient semantic search over medical literature.
- The system supports both **local models** and integration with **Open AI's GPT-3** for advanced reasoning capabilities.
- An end-to-end workflow includes **image analysis**, **knowledge retrieval**, **report generation**, and historical comparison of scans.

---

#### 📁 Project Structure Overview  
The project follows a well-organized structure with distinct modules for:
- **Main entry point (`main.py`)**
- **Configuration management (`config.py`) **
- **Agent definitions and workflows (`crew/agents.py`, `tasks.py`, etc.)**
- Tools for **CT analysis**, knowledge retrieval, and **report formatting**
- Integration with **langchain components** for document loading, embedding, and retrieval
- Utility functions for **DICOME parsing**, **image processing**, and report formatting

---

### 💡 How to use  
To run the application, follow these steps:

#### ✅ Prerequisites  
Ensure you have Python 3.8+ installed along with required dependencies. You can install the necessary packages via pip:

```bash  
pip install -r requirements.txt
```
> Note: The actual `requirements.txt` may not be present in the repo; ensure all dependencies are manually installed or referenced from the codebase.

#### 🚪 Run the Application  
Use the following command to start the system:

``` bash
python3 main.py
````

#### 🧾 Example Usage  
For basic operation:

``` shell
python.main.py --input_path ./sample_images/chested_ct_1.dicom --output_folder ./reports
``

For multiple image analysis:

```shell
python(main.py -- input_path ./samples_images/ -model open ai
`` 

To use a local model instead of OpenAI:

```sh
python/main.py -- image_path ./ samples_images/ –model local
``  

---

### ✅ Citation  
No citation information was provided in the repository.

---

This project represents a sophisticated implementation of AI-driven medical diagnostics, combining state-of-the-art multimodal AI models with collaborative agent systems to support clinical decision-making.