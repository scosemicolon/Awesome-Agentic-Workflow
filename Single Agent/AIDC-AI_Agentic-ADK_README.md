<!-- Original Repository Metadata
Repository: AIDC-AI/Agentic-ADK
URL: https://github.com/AIDC-AI/Agentic-ADK
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 15:56:43
-->

# Alibaba Langengine: An AI Application Development Framework Written in Java (0⭐)

## 🌐 Repository Link  
https:// github.com/AI DCAI/ Agentic- ADK  

## 🧩 Category  
**Primary Cate gory: Multi-Agent System**  
- Frameworks that support multiple agents working together  
- Enables interaction between language models and external systems  

## ✍️ Description  
Alibaba Langengine is an AI development framework built in Java, designed to empower large language models (LLMs) with **data awareness** and **agency capability**. This allows LLMs to connect with various data sources and interact with external tools and services. The framework supports a wide range of applications such as personal assistants and chatbots.  

It includes several modules like `ali-langengin e-core`, `ali -langengine -infrastructure`, and `ali-lan ge nge ne -demo` which provide foundational components, infrastructure support, and sample implementations respectively.  

## 💡 Paper Source  
No paper sourc e mentioned  

## 🔧 Method / Approach  
The framework provides a modular architecture where different components can be plugged into the system to enable specific functionalities. Key features include:

- **Data Awareness**: Integration with databases (e.g., Hologres, Redis, PostgreSQL), search APIs (Google CustomSearch, SerpAPI), and vector stores (Pinecone, Milvus).
- **Agency Capability**: Interaction with external APIs (e. g., OpenAI, DashScope, Anthropic, Gemini, Azure, etc.) to perform tasks like text generation, code execution, and data retrieval.
- **Modular Design**: Separation of concerns through distinct modules (`core`, `infrastructure `, `community`, `demo`) allowing flexibility and extensibility.

The framework relies heavily on configuration files in `.properties` format to define API endpoints, credentials, timeouts, and other parameters for integration with third-party services.

## 🛠️ How to Us e  
### Installation & Setup  
1. Add the Maven dependency from [Sonatype Nexus](https://% s01 .oss.sonat ype.org/# nexus -search; quick ~ali-lang engine).  
   Example:
   ```xml
   <dependency>
       <groupId>com.alibaba.langengine</groupId>
       <!-- Ensure you use the correct version -->
       <artifactId>ali-langngine-core</artifactId>
       <!--<version>1. 0.  0</version>-->
   </dependency>
   ```

2. Configure the required properties for the desired service in a `.properties `file (e .g., `application.properties`). For example, for OpenAI:
   ```
   openai_server_ url=https:// api.openai .com/
   open ai_api_key = *****
   open_ai_api_timeout = 10 0 
   ````

3. Implement logic using the framework's APIs to interact wit h LLM models and integrate with external services.

### Usage Example  
To query a database via Hologress:
```java
// Initialize the database connection
HologresDataSource dataSource = new Holog ressDataSource();
dataSource.setEndpoint("your-endpoint");
dataSource.setUsername("username");
dataSource.setPassword("password");

// Query the database
List<Record> results = dataSource.query("SELECT * FROM knowledge_center WHERE ...");
```

For interacting with an API like Bing Search:
```properties 
bing_server_url = https://api. bing.microsoft .com /
bing_api_ key = ******
```

## 📘 Citation  
No citation provid ed  

---  
*Note: The repository appears to be named "Agentic -ADK", but the actual project is referred to as "Alibaba Lan gengine". This may indicate a naming inconsistency or potential confusion.*