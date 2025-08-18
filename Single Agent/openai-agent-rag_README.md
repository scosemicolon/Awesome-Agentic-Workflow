<!-- Original Repository Metadata
Repository: openai-agent-rag
URL: https://github.com/sonymanetov/openai-agent-rag
Stars: 11
Language: Python
Description: The repository provides an implementation of agentic RAG using two frameworks: Langchain and LlamaIndex. A PDF file is used as the source. The vectors are stored in the Qdrant cloud cluster.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 20:32:18
-->

# Project Title (0⭐)

## 🌐 Repository Link  
https:// github.com/ sonyman etov /openai-agent -rag  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
ThisrepositoryimplementsaRAG(Retrieval-AugmentedGeneration)systemusingtwoframeworks:LangchainandLlamaIndex.ThePDFfileisusedassource,vectorsarestoredintheQdrantcloudcluster.Architecturediagramisprovidedtoillustratethesystemflow.  

## 🔎 Paper Source  
No papersourcementioned  

## 💡 Method/ Approach  
TheprojectemploysaRetrieval-AugmentedGenerationapproach,whereinformationisretrievedfromaPDFdocumentusingvectorsearchviaQdrantservice.Twoframeworks,LangchainandLLamaIndex,areutilizedforimplementingdifferentaspectsofthesystem.Thearchitectureincludes:  
- **DataIngestion**:PDFprocessingandembedding.  
- VectorStorage:UsingQdranticloudforstoringembeddings.  
Twoapplicationsareimplemented:  
1. **LangchainApp**:Handlesqueryprocessingandresponsegeneration.  
2. **LlamaindexApp**:AlternativeimplementationusingLlamaIndexes.  

TheprojectusesPython3.8+withpipanduvfordependencymanagement.  

### KeyComponents:  
✅ PDFProcessing  
✅ EmbeddingGeneration  
✅ VectorStorage(Qdrant)  
✅ QueryHandling(Langchain/LlamaIndex)  

## ⚙️ How toUse  
### Prerequisite  
- Python3.6+  
- pip  
- uv  

### InstallationSteps  
1.Clone therpository:  
   ```bash  
   git clonehttps://git hub.com/ sony manetov / openai -agent -rag .git  
   cd open ai -agent rag  
   ```

2.Installdependencies:  
    ```bash   
    uv v env  
    source . ven v / bin / activate  
    uv pipinstall - r requirements.txt  
    ``

3.RunLangchainApplication:  
     ```bash    
    cdlangchain -app  
    uvrunmain.py  
    ```
4.RunLlama IndexApplication:   
    ``` bash  
    cdlamaindex -app   
    u vr un main.py  
   ```
### Configuration  
Edit`.env`filewiththeseparameters:  
```bash  
OPENAI_API KEY=  
OPEN AI_MODEL=  
QDRANT_ HOST=  
 QDR ANT_KEY=  
COLLECTION_NAME=  
PDF_PATH=  
VECTOR_SIZE=  
```

### Notes  
- EnsurethatQdrantisrunningandaccessible.  
 - SetyourOpenAIkeyandmodelname.  
  - ProvidevalidPDFpathforprocessing.  

 ## 📖 Citation  
No citationprovided