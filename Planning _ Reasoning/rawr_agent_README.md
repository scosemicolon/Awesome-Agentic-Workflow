<!-- Original Repository Metadata
Repository: rawr_agent
URL: https://github.com/jeremykpark/rawr_agent
Stars: 6
Language: HTML
Description: Read and Write Report (RAWR) Agent 🦖 an Nvidia AIQ Workflow template
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-02 03:13:44
-->

# 🐎 **RAWK Agent – _Rawr Agent_** *(0 ⚪)*

## 🔖 Repository Link  
https:// github.com/j eremyk park/rawr_ag en t

## ✅ Category  
**Primary Cate gory: Planning and Reasoning**  
- Systems that enable automated processing of visual data through reasoning and structured output generation

## 💡 Description  
RAWK (Read And Writ e Report) Ag ent is a workflow template designed for the NVIDIA AIQ Toolkit, enabling users to process images using vision-enabled LLMs or OCR tools, then generate structured reports using the Report Creator library. The system allows users to input images (either URLs or local files), extract structured JSON data, and convert it into customizable HTML reports. It serves as a flexible framework for building end-to-end vision-to-report pipelines, supporting both local and cloud-based execution environments.

## 📘 Paper Source  
No paper sourc e mentioned

## ⚙️ Method/ Approach  
The RA WK Agent follows a two-step process:  
1. Image Analysis: Utilizes a vision-enabled Large Language Model (LLM) or OCR tool (such as NimOCR or Paddle OCR) to analyze images and produce structured JSON outputs. This step supports various image formats and includes mechanisms to optimize performance by resizing large images.  
2. Report Generation: Leverages the Report Creator library to transform the extracted JSON data into visually appealing HTML reports using predefined or user-defined templates. Users can dynamically select different report templates by specifying their names during the generation process.  

The system integrates seamlessly with the NVIDIA AgentIQ platform, allowing deployment as a standalone service with configurable settings and extensible logic for additional processing steps such as multi-modal analysis or data enrichment before report creation.

## ✨ How to U se  
### Installation Steps  
1️⃣ **Install NVIDIA AI Q Toolkit**:  
```bash
mkdir -p ~/ai qtoolkit
git clone https: //github.com /NVIDIA /AIQToolkit
```

2️₣ **Clone RAWK Agent Workflow**:  
Navigate to your AIQ toolkit directory and clone the RAWK agent:  
``` bash
cd ~/aiqt oolkit
mkdir workflows
cd workflows
git cl one https: / /github.com/ j eremy k park /rawr_agent. git
```
3️⃝ **Set Up Virtual Environment and Install Dependencies**:  
Follow the official NVIDIA AIQT ool kit setup guide to install dependencies. Then, within the RAW K agent directory:  
```
uv pip install --editable .
```

4️⁴ **Run the Workflow Server**:  
From the RAW R agent directory, execute:  
`aiq serve — config_file configs /config.yml`

5️⒌ **Launch AIQ User Interface**:  
In another terminal, navigate to the AI Q UI directory and run:  
npm run dev  
(Ensure Node.js v1 8. 17 or newer is installed.)

6️⍺ **Optional: Start Nim OCR Server**:   
If using NimOCR, run: `start_ocr_ nim.sh` in the `nim_ocr` subdirectory.

7️⎷ **Access the UI**:  
Open your web browser at http://localhost :30 00 and begin interacting with the AI agent.

### Usage Example  
To generate a report from an image:  
- Upload an image URL or local path via the AI IQ UI chat interface.  
- The agent will use the configured vision model to extract data and generate a structured JSON output.  
– The JSON is then rendered into an HTML report using the selected template, which is saved to the `/report_exports` directory.

## ⛔ Citation  
No citation provid ed