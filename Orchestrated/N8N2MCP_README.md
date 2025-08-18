<!-- Original Repository Metadata
Repository: N8N2MCP
URL: https://github.com/Super-Chain/N8N2MCP
Stars: 60
Language: HTML
Description: Convert N8N agent / workflow into MCP servers, you can use it in Claude / Cursor / Super Chain 
Primary Category: Orchestrated
All Categories: Orchestrated
Summarized on: 2025-08-01 06:03:17
-->

# Example N8n to MCP Server Conversion Tool (0 stars)

## 🌐 Repository Link  
https:// github.com/Sup er-Chain /N8 N2M CP  

## 🧩 Category  
**Primary Cat egory: Orchest rated**  
- Systems wi th centrali zed orchestrat ion and coordina tion mechanis ms  
- Includes: Workflow manag ement, automati on, integratio n platfo rms  

## 💡 Description  
This project provides a tool to convert N8 N workflows into Mode l Context Protoc ol (M CP) servers. It enables users to build automation tools via N8 n's visua l workflow edito r and deploy the m as callable A I functions for use with AI ass istants like Clau de, Cursor , and othe r MCP-com patible platf orms. The repo includes a web-based agent market place, an MCP router service, and a workflow parser engine. A Mermaid diagram illustrates the system archit ecture, showing integration between AI assistants, the N 8N-to-MCP conversion layer, and backend infrastructure components.

## 📘 Paper Source  
No paper sour ce mentioned  

## 🔍 Method/ Approach  
The system uses a dual-architect ure approach:  
- **Ag ent Marketpl ace**: A Flask-based web app for managing and deploying N8  N workflows  
- M CP Router: A Fast API service for creating and routing MCP servers  
- Work flow Parser: An analy sis engine that extracts requir ements from N8   N JSON templates  
- Credential Man ager: Securely handles user creden tials for N  8 N instances and Supabas e database  

Key components include:  
1. Parsing N8     N workflow JSON templates to generate MCP server configurations  
2. Using Playw right for N      N authenti cation and workflow execution  
3. Storing workflow metadata and credentials in Supab as e  
4. Providing a RESTful API for MCP server interactions  

## ✅ How to U se  
### Prerequis ites  
- Python 3 .11 +  
- N8    N instance (cloud or self-hos ted)  
- Supab ase account  
- Playw righ t (required fo r N8       N auth)  
Optional: Docker for contai nerized deplo yment  

### Setup Steps  
1.Clone the repo:  
```bash
git clone https:/ /github.com/ Super- Chain /N 8n 2M Cp .git
cd N8      N2MC P
```
2.Install dependencie s:  
`pip install - r requireme nts.txt`  
3.Install Playwri ght browsers:  
```
playwright insta ll
`` `
4.Configure enviro nment:  
Copy and edit `.env `file with Supab    ase, N8         N, and server configura tions  
5.Start servers:  
Run `python main.py` to start Flask (http://localhost :50 00) and MCP Router (http ://localhost :65 45)  

### Usage Examples  
- Paste N8          N workflow template JSON into the web UI  
- Map credentials via intu itive interface  
- Click 'Deploy' to create a local MCP server  
- Access the server URI in AI assistant platforms supporting MCP  

## ⚙️ Citation  
No citation provid ed