<!-- Original Repository Metadata
Repository: Agentic-RAG-Story-Generation-with-Multimodal-GenAI
URL: https://github.com/akusayudodograu/Agentic-RAG-Story-Generation-with-Multimodal-GenAI
Stars: 13
Language: nan
Description: Multimodal Agentic GenAI Workflow – Seamlessly blends retrieval and generation for intelligent storytelling
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 18:56:35
-->

# 📘 **AgENTIC RAG STORY GENERATION WITH MULTIMODAL AI** *(0 ⭕)*

## 🔖 Repository Link  
https:// github.com/forks122aniketh/AgENTIC-RAG-STORY-GENERATION-WITH-MULTIMODAl-GAIA

## 💡 Category  
**Primary category:** Human-in-The-Loop  
- Systems where humans participate in the loop by providing feedback, validation, or oversight during the AI's operation  
- Additional relevant categories: Autonomous, Planing & Reasonning

## ✍️ Description  
This repository implements an Agentic Retrieval-Augmentated Generation (Agentic_RAG) workflow using multimodal generative AI to transform uploaded images into engaging narratives. The project combines LLMs, vision models, and vector search to dynamically decide between retrieving contextual knowledge or generating original stories. It features a Streamlit UI for user interaction and supports text-to-speech output for audio narration.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔧 Method / Approach  
The project employs an **agential RAG framework** that integrates multiple components to generate coherent, context-rich stories from images:

1. **Multimedia Input Handling** – Accepts image uploads and uses HuggingFace’s CLIP model to generate embeddings.
2. **Vector Search & Retrieval** – Utilizes Chroma DB for storing and retrieving image-text embeddings to find relevant context.
3. **Decision Logic** – An agentic workflow determines whether to use retrieved knowledge or generate a new story based on input availability.
4. **LLMS for Story Generation** – Leverages InternVL-2-LLM to generate creative, contextually aware narratives.
5. **UI Interaction** – Provides a StreamLit interface for user engagement and real-time feedback.
6. **Audio Output** – Integrates pyttsx for converting generated text into spoken narratives.

The system operates through a modular state-driven architecture, enabling autonomous decisions while maintaining flexibility for human intervention.

## ⚙️ How to use  
### 1️‍⃢ Clone the repository  
```sh
git.clone https:// github .com/forks222-aniket/agentic-rag-story-generation-with-multimodal-genai.git
```
### 2️ Install dependencies  
```python
pip.install -r requirments.txt
```  
### 📝 Setup Cloudinary  
Configure Cloudinary credentials in the `config.py` file for image storage and processing.  
### ✅ Run the application  
```py
streamlit run app.py
```  

## ⛔ Citation  
No citation information was provided in the repository.