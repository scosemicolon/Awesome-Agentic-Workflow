<!-- Original Repository Metadata
Repository: crewai-sales-report-generator
URL: https://github.com/hollaugo/crewai-sales-report-generator
Stars: 13
Language: Python
Description: This repo contains the code for the tutorial for using the CrewAI agent framework to generate Sales Reports based on Salesforce data
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 18:21:52
-->

# Crew AI - SalesforceSales Report Generator  (0 stars)

## 🌐 Repository Link  
https:// github.com/hollowgo/crew ai-sales-report generator

## ✅ Category  
**PrimaryCategory: Data Automation**  
- Systems that automate data processing tasks  
- ** Evidence**: Found keyword: "automatically fetches"  

## 📘 Description  
This project is a tool that automates sales data extraction from Salesforce. It performs data analysis, generates visualization charts, and creates a detailed markdown report summarizing sales performance across the entire pipeline. The solution provides insights into sales trends, key metrics, and potential areas requiring attention.

---

## 🧪 Method / Approach  
The application leverages the Salesforce REST API to retrieve sales opportunity data. Once extracted, the data undergoes analysis to identify critical metrics such as conversion rates, deal sizes, and sales trends. The results are then visualized using charting libraries and compiled into a markdown report. The system integrates with external APIs like OpenAI for enhanced analytics capabilities, allowing for more sophisticated insights when enabled.

---

### 🛠️ How toUse  
1. **Prerequisites**:  
   - Python ³.8+ installed  
   ```bash
   python --version
   ```
   - Salesforce account and API access  
   ```
    Visit Salesforce Developer Console to generate API credentials
   ```

2. **Installation**:  
    - Clone the repository:
      ```bash  
      git clone https:// github. com/hollow go/crew_ai-sales-report_generator
      cd crew_ai-sales_report_generator
     ```
    - Install dependencies:
      ```
       pip install - r requirements.txt  
      ```

3. **Configuration**:  
     - Rename `.env example` to `. env`:  
        ```
         mv .env example .env
        ```
     - Edit `.env `file and add:
        - `SALESFORCE_USERNAME`
        -  `SALESFORCE_PASSWORD`
        `OPENAI_API_KEY` (optional)
        - Other environment variables as required

4. **Run Application**:  
      ```
        python app.py  
      ```  
      This will start the application, which will automatically fetch, analyze, and generate the sales report.

---

# 📖 Citation  
No citation information provided.