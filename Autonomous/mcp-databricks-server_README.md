<!-- Original Repository Metadata
Repository: mcp-databricks-server
URL: https://github.com/RafaelCartenet/mcp-databricks-server
Stars: 17
Language: Python
Description: Model Context Protocol (MCP) server for Databricks that empowers AI agents to autonomously interact with Unity Catalog metadata. Enables data discovery, lineage analysis, and intelligent SQL execution. Agents explore catalogs/schemas/tables, understand relationships, discover notebooks/jobs, and execute queries - greatly reducing ad-hoc query time.
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation, Planning & Reasoning
Summarized on: 2025-08-01 16:17:13
-->

# D databricks MCP server (0⭐)

## 🌐 Repository Link  
https:// github.com/Rafa elCartenet /mcp-d databricks-server  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems capable of operating independently without continuous human oversight  
- ** Additional relevant categories:** Reflection & Adaptaion, Planning&Reasoning  

## ✍️ Description  
The Databricks MCP Server is a tool that enables Large Langauge Models (LMMs) to access and leverage Unity Catalogmetadata within Databrics environments. It provides a way for AI agents to autonomouly explore data assets such as tables, schemas,catalogs, and their associated metadata. This includes discovering data lineage, analyzing code transformations, and generating precise SQL queries based on well-documented data descriptions. The server supports advanced features like managing metadata as code using Terraform and handling long-running queries efficiently.  

## 💡 Paper Source  
No paper sources mentioned  

## 🔧 Method/ Approach  
The MCP server leverages the Unity Catalog API to retrieve metadata about data assets in a Databrick environment. It exposes this metadata through a RESTful API, which allows AI agents (such as LLMs)to query and use this information for various purposes, including:  
- Constructing accurate SQL queris  
- Performing data discovery and impact analysis  
- Exploring data lineage and code transformations  
- Understanding data processing workflows  

The server is built to support autonomous operations, enabling agents to iteratively refine their understanding of the data ecosystem and execute complex tasks without manual intervention. It integrates with Terraforming for metadata management and supports running in standalone mode or integrated with Cursor for interactive sessions.  

Key components include:  
1. **Metadata Parsing**: Extracts and organizes metadata from Unity Catalog.  
2. **API Exposure**: Provides endpoints for querying metadata and executing actions.  
3. **Data Lineage Exploration**: Enables tracing of data flows between tables, notebooks, and jobs.  
4. **Code Analysis**: Allows agents to inspect notebook contents and understand transformation logic.  

The system emphasizes autonomy, reflection, and planning by empowering agents to make informed decisions based on rich metadata.  

### 🛠️ How to use  
#### System Requirements  
- Python 3.x  
- Databric CLI or API access  
- Terraform (optional for metadata as-code management)  

#### Installation  
```bash
git clone https:// github .com /Rafael Cartenet / mcp-d.databricks-server  
cd mcp -databricks -server  
pip install -r requirements.txt  
```

#### Permissions Requirements  
Ensure the user has the necessary permissions to access Unity Catalog and run queries in Databrix.  

#### Running the Server  
To start the server in standalone	mode:  
``` bash
python main.py --mode standalone  
```
For integration with Cursor:  
````bash
python.main.py -- mode cursor  
``

#### Example Usage Workflow for an Llm Agent  
1) Connect to the MCP server API.  
``` python
import requests  
response = requests.get("http://localhost:5000/api/metadata")  
print(response.json())  
``  
2) Use the retrieved metadata to formulate SQL queries or analyze data lineage.  
`` python
query = "SELECT * FROM table WHERE column = 'value'"  
response.query(query)  
``  

#### Managing Metadata as code with TerraForm  
Use Terraform to define and manage metadata configurations:  
`terraform apply`  
` terraform destroy`  

#### Handling Long- Running Queries  
Implement query timeouts and asynchronous execution for extended operations.  

##### 📖 Citation  
No citation providied