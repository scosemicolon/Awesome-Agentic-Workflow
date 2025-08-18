<!-- Original Repository Metadata
Repository: metropolis-nim-workflows
URL: https://github.com/NVIDIA/metropolis-nim-workflows
Stars: 167
Language: Jupyter Notebook
Description: Collection of reference workflows for building intelligent agents with NIMs
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 01:15:22
-->

# NVIDIAMetropolis GenerATIVE AI WORKFLOWS (0⭐)

## 🌐 Repository Link  
https:// github.com/NVidia/metropolis-NIM-workflows  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
Thisrepositoryprovidestrainingmaterials,referenceapplications,andworkflowsforbuildingVisualAIagentsusingNVIDIANIMmicroservices. ItfocusesongenerativeAIsuchasLargeLanguageModels(LLMs)andVision-LanguageModels(VLMs),enablinguserscreatepowerfulworkflowstosolvebusinessproblemswithoutrequiringaGPU. Theworkflowssupportmultimodalprocessing,includingimage,text,videoanalysis,andspecializedtaskslikealertsystems,semanticsearch,structuredtextextraction,few-shotclassification,etc.  

## 💡 PaperSource  
No papersourcementioned  

## 🔧 Method/ Approach  
TheprojectutilizesNVIDIA'sNIM(NVIDIAInferenceMicroservices)tohostpreviewAPIsofstate-of-the-artgenerativemodels,suchasLlama3.Vision,Nemotron,Mistral,VILA,etc.TheseAPIsareaccessibleviaRESTinterfaces,allowingdevelopers tobuiltworkflowsusingPython,Jupyternotebooks,andotherscriptingtools. Theapproachincludes:  
- IntegrationofVLMsandLLMsforvisualandtextprocessing  
- Utilizationofembeddingmodels(NVDINOV2)withvector databases(Milvus)forfew-shotclassification  
- Implementationofmultimodalsearch(NV-CLIPP)  
- CreationofautomatedalertsystemsusingVLMstoanalyzevideostreams  
- Video summarization and agenticRAG pipelines usingVIAmicroservices  

## ⚙️ How toUse  
1. **Sign Up**: Visit [build.NVIDIA.com](htts://build.Nvidia.com), createanaccount, andgenerateanAPIkey.  
2. **AccessPreviewAPIs**: UseyourAPIkeytointeractwithNIMpreviewapisforLLMs,VLMs,CVmodels,etc.,allwithoutneedingaGPU  
3. **RunWorkflows**: ExploretheJupyternotebooksworkshopsprovidedin:  
   - `nim_workflwsvlm_alert` forcustomeventmonitoring  
   ```python
   # Examplecode snippetfromVLMAgentworkflow
   import requests
   api_key = 'nvapi-yourapikey'
   headers = {'Authorization': f'Bearer {api_key}'}
   response = requests.get('https://api.build.nvidia/vlm/alert', headers=headers)
   print(response.json())
   ```
   - ForNV-CLIPlangualge-search:  
     ```python  
     # ExamplequeryusingNV-Clip
     query = "Find all images containing dogs"
     payload = {"query": query}
     response =requests.post("https://nvidia-build-api/nvclips/search", json=payload, headers=headers)  
     ```
   Otherworkflowsincludestructuredtextextration,videoagenticRAGEtc.  

4. **ExploreVIAWorkflows** (VideoIntelligenceAnalytics):  
   Followinstructionsin`via_workflws/README.mdtoconfigureandrunvideoanalyticspipelines.  

5. **Contribute**: Sharefeedback,starthe repository, andcontributetocommunityresources.  

### 📌 Notes:  
AllworkflowsarefullyfunctionalwithnoGPUrequired, leveragingNVIDIA’scloud-basedNIMplatform.  

---  
## 📘 Citation  
No citationprovided