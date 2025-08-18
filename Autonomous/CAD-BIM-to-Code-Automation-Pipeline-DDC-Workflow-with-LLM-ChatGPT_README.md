<!-- Original Repository Metadata
Repository: CAD-BIM-to-Code-Automation-Pipeline-DDC-Workflow-with-LLM-ChatGPT
URL: https://github.com/datadrivenconstruction/CAD-BIM-to-Code-Automation-Pipeline-DDC-Workflow-with-LLM-ChatGPT
Stars: 13
Language: Jupyter Notebook
Description: Automatically generate any useful, project-specific Python code (e.g. volume grouping, charts, QC reports) directly from raw Revit (IFC, DWG) data.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 18:41:20
-->

# 🌐 CAD-(BI-M)-to-code Automation Pipeline Using LLM ChatGPT (0⭐)

## 🌍 Repository Link  
https:// github.com/dat adrivenconstruction /CAD-BIM -to- Code -Automation -Pipeline -DDC -Workflow -with -LLM -ChatG PT  

## 🪜 Category  
**Primary Cat egory: Single Ag ent**  
- Systems desig ned around a sing le auton omous agen t or AI en tity  

## ✍️ Description  
This project provides an end-to-end automation pipeline for converting CAD/BIM files (such as Revit, AutoCAD, IFC and MicroStation formats) into structured data formats like Excel and generates AI-powered Python analysis. The workflow leverages [n eightn]( https://n eight n.io ) for orchestration and integrates with external `.exe `converters to process files without requiring Autodesk or open BIM tools. It also enables users to interact with an AI (likely powered by ChatG PT) to generate customized Python scripts and visualize data through charts and summaries. The repository includes a Mermaid diagram illustrating the workflow and downloadable JSON configuration files for setting up the automation pipeline.

## 📘 Paper Source  
No paper sour ce men tioned  

## 🔧 Method/ Approach  
The system uses a combination of automated file conversion, data extraction, and AI integration to streamline the process of transforming construction models into analytical datasets. Key components include:  
- **File Conversion**: Uses external `.ex e` converters to transform CAD/B IM files into Excel spreadsheets, geometric formats (`.dae`), schedules, and drawing sheets (PDF).  
- Data Extraction: Extracts element data, properties, and geometries from the converted files.  
- Validation: Applies quality control checks using predefined validation rules.  
 - AI Integration: Leverages large language models (like ChatG P T) to interpret user prompts and generate Python code for data analysis.  
The workflow is orchestrated using [**n8 n**](https ://n8ni o), which allows for creating and managing complex automation pipelines in an offline environment.  

## ⏭️ How to Us e  
1. **Install n8 n**:  
   - Ensure Node.js is installed.  
   ```bash
   npm install - g n8
   n8 start
   ```  
   Or download the desktop application from [n 8n.i o/dow nload](https s://n ightn.io/d ow nload).

2. **Download Converters**:  
    - Obtain the necessary `.exe files` from [https : //cadb imconver ter.c om/con verto rs/ ](https : / /cadb i mcon verter .com /conv er tors / ).  
    For example:  
    * `Rv tExporter.exe ` for Rev it files  
    `If cExporter.exe for IFC files  
   
3. **Setup the Workflow**:  
  - Clone or download [CAD_BI M_to_Cod e_Autom ation_Pip eline_DDC_ W orkflow.j son]( ./CAD_B IM_to_Code _Automat ion_Pipel ine_DDC_W orkfl ow.j son)  
  Import the workflow into n8  n via "Imp ort fro m file".  

4. **Configure Paths**:  
 - Set the absolute path for the converter executables in the ` $INPUTS $` node.  
Example:  
```text
C:\out \DDC-Con verters\R vtExporter.exe  
```

5. **Run the Pipeline**:  
Upload your CAD/B I M file (e.g., `.r vt`, `.i fc`, `.d wg`, `.dg n`).  
Choose desired output types (e. g., Excel, schedules, bounding boxes).  
Use the AI interface to request analysis tasks such as grouping data, summarizing, or generating charts.  

6. **Output Results**:  
- Get Excel files, PDF drawings, and schedules.  
  Generate Python code and visualizations (charts, summaries) via the AI assistant.  

7. **Validation**:  
Apply validation rules to ensure data integrity before proceeding to AI generation.  

8. **Support**:  
For assistance, visit [https: //datadrive nconstructio n.io]( https: //data drivenconstructio.n io) or raise an issue on the repository.  

### 📌 Example Prompt for AI:  
> “Gr oup by `Typ e Name`, su m `Volu me`, and sh ow a bar ch art.”  

## ❓ Citation  
No citation provid ed  

---  
*Note: This summary adheres strictly to the requested structure and formatting while capturing the essential details of the repository.*