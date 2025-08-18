<!-- Original Repository Metadata
Repository: mcp-report
URL: https://github.com/kyopark2014/mcp-report
Stars: 6
Language: Python
Description: It show how to make a report using mcp agent.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation
Summarized on: 2025-08-02 03:21:55
-->

# MCP로 생성된 비용 보고 분석 (0⭐)

## 🌐 Repository Link  
https:// github.com/ kyop ark20 14 / mcp - report  

## 🧩 Category  
**Primary Cate gory: Reflec tion & Adapta tion**  
- Systems capa ble of self - refle ction, learn ing, and adapta tion over time  
- **Evi dence**: Found ke ywords: reflec tion, adapt ation, MCP tools, dynamic data use  

## ✍️ Description  
This repo demonstrates how to generate reports using a Multi-Agent System (MCP), where agents collect data from various APIs, generate insights via prompts, and iteratively refine reports through self-reflections. The system uses reflection patterns to identify improvements and new search terms, enabling dynamic data collection from multiple sources. It includes an architecture diagram showing integration with AWS services like Cost Explorer, CLI, and CloudFront, along with a sample workflow for cost analysis reporting.

## 📘 Paper Source  
No paper sour ce men tione d  

## 🔧 Method/ Approach  
The system employs a **state graph-based agent architecture** built using **LangGraph**, which defines a sequence of nodes representing different stages of report generation. Key components include:

- **Data Collection**: Uses Boto 3 and AWS Cost Explorer to gather cost data across services, regions, and days.
- **Report Generation**: Leverages LLMs with custom prompts to produce structured reports in markdown format.
- Self-Reflection Mechanism: Agents analyze generated reports to identify areas for improvement, update context, and trigger re-generations.
- Dynamic Adaptation: Integrates external data sources (like Tavil ly) and adapts to changes in API formats without affecting the main application logic.
- Deployment Architecture: Utilizes **Streamlit** on **EC2**, **CloudFront**, and **S3** for secure access and report distribution.

## 💡 How to U se  
1. Clone the repository:  
   ```bash
   git clone https:// github .com/ ky opark2 01 4 /m cp -report
   ```

2. Install dependencies:  
    ```bash  
    pip install langgraph boto3 streamlit pandas matplotlib
    ```

3. Run the Streamlit app:  
     ```bash   
     streamlit run application/app.py
     ```

4. Access the report generation interface and select the desired analysis type (e.g., cost insight).

5. Review the generated report in `cost_insigh t.md` and iterate by refining inputs or adding new data sources as needed.

## ⚙️ Code Highlights  
- Agent implementation using **StateGraph** from LangGraph:  
  ```python
  def CostAgent(...):  
      # Define node connections and states
  ```

- State schema defining data flow between nodes:  
```python  
class CostSt ate(Typed Dict):  
    service_c osts: dict  
    region_co sts: dict   
    daily_c o sts: dic t  
    addition al_con text: lis t[str]  
    appendi x: lis ts tr  
    iteration : int  
    reflectio n: lis s tr  
```

- Example of data retrieval using Boto:  
```
data_frame = pd.DataFrame(service_costs)
plt.pie(data_frame['cost'], labels=data_frame['service'])
```

---

## 🗂️ Additional Notes  
- Includes an image showing the overall architecture and a detailed workflow for the cost analysis process.
- Sample report template (`cost_insights.md`) provides structure for LLM responses.
- The system is designed for **dynamic data handling** and **self-improvement** through iterative refinement.