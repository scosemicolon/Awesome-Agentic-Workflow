<!-- Original Repository Metadata
Repository: KB_microservice
URL: https://github.com/daveshap/KB_microservice
Stars: 75
Language: Python
Description: KB (knowledge base) microservice powered by GPT4. For chatbots, cognitive architectures, and autonomous agents
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 04:49:37
-->

# KB_microservice (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/dave shap/ KB_microservic e  

## 🧩 Category  
**Primary Cat egory: Knowledge Management System**  
- Systems focused on organizing, storing, and retrieving information  
- Tools for managing structured data like articles, documents, or knowledge bases  

## ✍️ Description  
The **KB Microservice** is a lightweight Python application built with Flask that provides RESTful APIs for managing a knowledge-base (KB) of textual articles. Users can create, update, and search for articles using a simple API interface. The microservice leverages OpenAI’s GPT models to process natural language inputs and automatically generate structured content such as titles, descriptions, and keywords for the articles stored in YAML format.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧠 Method/ Approach  
The KB_microserveice employs the following technical components:  
- **Flask**: A lightweight web server framework used to expose RESTful endpoints (`/create`, `/search`, `/update`).  
- YAML Files: Used to store structured KB articles with metadata such as title, description, and content.  
- Directory Tracking: A text file keeps track of the list of KB articles for easy access and management.  
  
The GPT language model from OpenAI is integrated to:  
1. Generate structured content (title, description) from raw text during creation.  
2. Process search queries to find relevant articles.  
3. Update article content based on new input.  

The system follows a client-server architecture where the Flask backend handles requests and interacts with the local storage system (YAML files).  

## ⚙️ How to use  
### Installation & Setup  
1️⃣ **Install Dependencies**:  
```bash
pip install -r requirements.txt
```

2️₣ **Configure API Key**:  
- Create a file named `key_ openai.txt`.  
- Place your OpenAI API key inside this file.  

3️⃝ **Prepare Storage**:  
Create a directory named `kb` to store YAML-formatted articles.  

4️⁴ **Run the Service**:  
Start the Flask application by running:  
```python
python kb_microservice .py
```
By default, the service runs on port `9989`.  

5️⒌ **Test the API**:  
Use the included test script `test_knowledge_base_service.py`, or send HTTP requests via tools like Postman or curl.  

Example Requests:  
**Create Article:**  
```json
POST /create
{
  "input":"This is a sample article."
}
```

**Search Articles:**  
 ```json
 POST /search
 {
   "query":"sample"
 }
 ```

**Update Article:**   
```json  
POST /update
{
    "title":"Sample Article",
    "input":"/This is an updated version."
}
```  

## ❓ Citation  
No citation information was provided in the repository.  

---  
*Note: The primary category has been adjusted from "Single Agent" to "Knowledge Management System" based on its functionality.*