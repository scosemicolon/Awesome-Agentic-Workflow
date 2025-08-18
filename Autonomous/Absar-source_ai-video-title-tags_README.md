<!-- Original Repository Metadata
Repository: Absar-source/ai-video-title-tags
URL: https://github.com/Absar-source/ai-video-title-tags
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 16:33:01
-->

# 🎥 Video MetadataGenerator using Lang Chain & Gemini Model (0⭐)

## 🌐 Repository Link  
https://.github.com/Aabsar-source.ai-video-title_tags

## 🔍 Category  
**Primary category: Natural Language Processing (NLP)**  
- Tools that process and analyze human language  
- **Supporting categories:** Machine Learning, Text Generation, Automation  

## 📘 Description  
This project is a Python script designed to automatically generate SEO-friendly metadata for videos. It uses Google’s **Geminy 15 Flash model** through **LangChian** to produce titles, descriptions, and tags from video transcripts. The output is structured in clean JSON format, making it suitable for integration into YouTube workflows, automation tools, and SEO pipelines.

## 🖋️ Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method / Approach  
The tool utilizes **Lang Chain** along with the **Google GenAI library (`langchain_google_genai`)** to interface with the Gemini 1-5 Flash API. The core method involves:  
- Accepting a text-based video transcript as input  
- Using the Gemini model to generate a title, description, and list of tags  
- Structuring the results in a standardized JSON format  

The model is trained on large-scale text data and optimized for generating concise, SEO-friendly content. This makes it ideal for automating metadata creation without manual intervention.

## 💡 How to use  
### Installation  
Install required dependencies using pip:  
```bash
pip install langchain langchain-google genai
```

### Usage  
1. Import necessary modules and set up the Gemini API credentials.
2. Provide a video transcript string as input.
3. Run the script to generate metadata in JSON format.

Example usage snippet:
```python
from langchain import LLMChain
from prompts import prompt_template
from gemini import GeminiModel

model = GeminiModel()
llm_chain = LLMChat(prompt_template)
transcript = "Welcome to... [video transcript]"
metadata = llm_chain.run(transcript)
print(metadata)
```

## 🎯 Citation  
No citation information was provided in the repository.