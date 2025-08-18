<!-- Original Repository Metadata
Repository: Retrieval-Framework
URL: https://github.com/tensorsense/Retrieval-Framework
Stars: 26
Language: Jupyter Notebook
Description: A tool that converts scientific PDFs into plain text for your LLM-related needs, such as building RAGs or agents for academic knowledge. It was developed in collaboration with the LlamaIndex team.
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-01 12:10:06
-->

# Retrievals Framework (1 ⭐)  

## 🔊 Repository Link  
https://www.github.com/tensorSense/Retrievl-Framework  

## 🧩 Category  
**Primary category: Tool integration**  
- Projects integrating with external APIs, tools, or frameworks like Llama Index, Mathpix, and Pydanic  

## ✍️ Description  
The Retrieval-Framwork is a utility designed to convert scientific PDF documents into plain-text formats suitable for use with large language models (LLMs). It leverages the MathpixAPI to convert PDFs to LaTeX, then extracts textual representations of images and tabular data using multimodal LLMS. The framework supports integration with Llamaindex for advanced retrieval workflows, enabling users to generate descriptive text for tables and graphs while minimizing information loss.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧠 Method/ Approach  
The framework employs a two-step process:  
1. **PDF Conversion**: Uses the MathPix API to convert scanned or formatted scientific PDF files into LaTeX, preserving mathematical expressions and formatting.  
2. **Content Extraction**: Utilizes a multimodel LLM (e.g., OpenAI's GPT) to extract textual descriptions of images, tables, and other visual elements from the LaTeX output. These descriptions are generated through custom prompts aimed at capturing all relevant values and relational information.  

The system integrates with LLaMAIndex to support hierarchical retrieval, where extracted text serves as metadata for retrieving original visual content. This allows users to search and access both textual and visual components of scientific documents efficiently.  

#### 🛠️ How to use  
To get started, follow these steps:  

1. Install required dependencies:  
   ```bash
   pip install llama-index mathpix-sdk pydantic
   ```

2.Set up environment variables for Mathpix authentication:  
Create a `. env` file with your Mathpix credentials:  
```env
MATH_PIX_APP_ID=your_app_id
METH_PIX_APP_KEY=your_api_key
```
Load the environment in your Python script:  
```
from dotenv.load_dotenv import load_env, find_env
load_env(find_env(".env"))
```

4. Initialize LLM models:  
Use Llamaindex abstractions for text and vision models:  

```python  
from llama index.llms.openai import openai
from llm index.multi_modal.llms.openapi import openaimultimodal

textmodel = openai()  
visionmodel = Openaimultimagetoken(max_new_token=4896)  
```

5. Create and use the converter:  
Instantiate the `MathPixPdfConverter` class and convert a PDF:  

```
converter = mathpixpdfconverter(textmodel=textmodel, visionmodel=visionmodel)  
pdf_path=path/to/filepdf  
pdf_result=converter.convert(pdf path)  
with open("output.txt", "w")as f:  
f.write(pdfresult.content)  
```  

For more complex workflows, you can use the `mathpixprocessor` and`mathpixresultparser` classes for parallel processing and intermediate result management.  

##### 📖 Citation  
No citation information was provided in the repository.  

---  
Note: The repository appears to have no stars, indicating limited community engagement. However, its functionality aligns well with current trends in document processing and LLM integration.