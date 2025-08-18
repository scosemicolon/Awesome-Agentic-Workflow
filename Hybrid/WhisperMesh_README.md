<!-- Original Repository Metadata
Repository: WhisperMesh
URL: https://github.com/Mouez-Yazidi/WhisperMesh
Stars: 14
Language: Python
Description: WhisperMesh is an advanced chatbot that integrates voice and text interactions, delivering personalized responses through LLM models and a sophisticated vector database. Leveraging the RAG framework from Haystack, it ensures engaging, data-driven conversations that adapt to your preferred style.
Primary Category: Hybrid
All Categories: Hybrid
Summarized on: 2025-08-01 17:58:05
-->

# Whisper Mesh 🌍🔊 (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/Mo uez-Ya zidi/ Whis perM esh  

## 🧩 Category  
**Primary Cat egory: Hybrid**  
- Hybrid approac hes combin ing multiple metodologies or technologie s  
- Multimodal inter action systems  
- Retrieval-Augment ed Generation (RAG) frameworks  
- Voice and text integrat ion  

## ✍️ Description  
Whisper Mesh is a hybrid chatbot application that combines voice and textual interactions to provide a seamless conversational experienc e. Built on top of Large Language Models (LLM), it uses the Haystack framework for document processing, Qdr ant as a vector databas e, and Groq's inferenc e APIs for speech-to-text and generativ e modeling. The system allows users to interact via both text and voice, enabling efficient document retrieval, contextual understanding, and personalized respons e generation. The project includes a Stream lit-based UI for document upload, query handling, and result display, along with integration of Cohere for embeddings and Gro q for speech processing.  

## ❓ Paper Source  
No paper sourc e mentioned  

## 💡 Method / Approach  
Whispers Mesh employs a multi-component architecture that integrates several modern AI/ ML technologies:  

1. **Speech-to- Text**: Uses the `whisper-large -v3` model from G roq Cloud to convert user voic e input into text.  
2. **Document Processing**: Leverages Haystack for document cleaning, splitting, and indexing.  
3. **Vector Embeddings**: Utilizes the Coh ere embedding model to transform text into vector representa tions, which ar e stored in Qdran t.  
4. **Retrie val-Augmented Generatio n (R AG)**: Combines retrieved documen t chunks with the `gemma -7b -it` generative mo del from Gro q to produce context-aware respon ses.  
5. **Audio Output**: Converts generated text back into audio for voice output.  

The system supports both text-based and voice-based interactions, offering flexibility in user communication styles.  

### Architecture Overview  
- **Frontend**: Streamlit UI for user interaction.  
- Backend: Haystack pipeline for document indexing and retrieval.  
    - Document cleaners, splitte rs, and emb edders.  
        - Uses Cohere embeddings.  
            - Stores vectors in Qd rant.  
                - Supports local or cloud deployment.  
                    - Qdr an t Cloud API is freely accessible.  
                        - Groq APIs for inference (speech-to-text, generative modeling).  
                            - Free beta access with rate limitations.  

Visual aids such as `technical_architectur e.png` and `app_guidelin e.png`, though not included in the text, likely illustrate the system flow and user interface.  

---

## 🛰️ How to U se  
### Prerequisite s  
1. Python ³.¹¹ or higher  
2.Groq API key (free beta access): [Gro q Console](https:/ /console.g roq.com/k eys)  
3.Qdrant API key: [Qu drant Cloud Login](https: //cloud.qd rant.io/login)  
4.Cohere embeddin g API key ([Coh er e API](ht tp://cohere .ai))  

### Setup Steps  
1.Clone the repo:  
```bash  
git clone git@github.com:Mouez -Yaz idi/Whisp erMesh.git  
cd Whispe rMesh  
```  

2.Create a `. env` file with your API keys:  
```
GROQ_API_KEY=your_groq_api_key  
COHERE_API_KEY=y our_cohere_api_key   
QDRANT_API_KEY =your_qdrant_api_key
```  

3.Install dependencies:  
Ensure all required packages are installed via pip (e.g., `streamlit`, `haystack`, `groq`, etc.).  

4.Run the applicati on:  
Use Streamlit to launch the web interface:  
 ```bash  
 streamlit run app.py  
``` 

### Usage Examples  
- Upload PDFs via the UI (max 2 00 MB per file).  
- Select between text or voice input.  
  - For voice: Click the microphone icon to record and send.  
   - For text: Type your question in the input box.  
      - System will return a text response and optionally an audio version.  

---  

## ⚑ Citation  
No citation provid ed