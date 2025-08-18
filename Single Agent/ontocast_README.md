<!-- Original Repository Metadata
Repository: ontocast
URL: https://github.com/growgraph/ontocast
Stars: 34
Language: Python
Description: Agentic Ontology Assisted Framework for Semantic Triple Extraction
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 09:47:55
-->

# Ontocast <img	src="https:/\/raw.githubusercontentcom/growgrapht/ontocache/refs/headsmains/docs/assetsfaviconico"	alt="AgenciOntologyTriplecastlogo"	style="height32x;width32"/> (⭐ 0)

## 🌐 Repository Link  
https:// github.com/growngraph/onto cast

## ✅ Category  
**PrimaryCategory:SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 📘 Description  
Onto Cast isaframeworkforextractingsemantictriplesfromdocumentsusinganagentic,ontologydrivenapproach.Itcombinesontologymanagement,natural languagenprocessing,andknowledgegraphs(serialization)tounstructuredtextintostructured,queryabledatatoconstructknowledgegraphs.

## 🧾 PaperSource  
No papersourcementioned

## 🔍 Method/ Approach  
Ontocastemploysanagentialframeworkthatintegratesontologyguidancewithnaturallanguageprocessing(NLP)andknowledgegraphserialization.Thecoremethodologyinvolves:  
- ** OntologyGuidedExtraction**: Ensuringsemanticconsistencyandcoevolvingontologies  
- SemanticChunking: Splittingtextbasedonsemanticsimilarity  
- EntityDisambigutation: Resolvingreferencesacrossdocumentchunks  
- Multi-formatSupport: Handlingtext,JSON,PDF,Markdown  
- TripleStoreIntegration: SupportingNeo4j(n10sandApacheFuseki  
- MCPCompatibility: ImplementingModelControlProtocolendpoints  

TheframeworkusesLLMsforprocessingdocumentsandgeneratingtriples,whicharethenserializedintoRDF/Turtleformatandstoredinthetriplesstore.

## 💡 How toUse  
### Installation  
Installviapip:  
```bash  
pip install onto cast  
```  
Orusinguv:  
```
uv add onto cast
```
### Configuration  
Copyandeditthe`.env.example`:  
``` bash  
cp env. example .env  
# Editwithyourvalues
``  
KeyconfigurationoptionsincludeLLMprovider,modelname,serverport,triplestoresettings,etc.

### RunningServer  
Runtheserverwith:  
 ```bash  
 uv runserv \  
     --ontologydirectoryONTOLOGYDIR \  
      --workingdirectoryWORKINGDIR
 ```

### APIUsage  
SendPOSTrequeststo`/process`withJSONorfileuploads:  
Example:  
 ```
 curl -XPOSThttp://localhost8989/process \  
   -H"Content-Type,application/json" \  
    - d'{"text":"Yourdocumenttexthere"}'
 ```

ProcessPDF:  
 `curl -XP OSthttp://urlport/process-F"file=@samplepdf"`

### DockerBuild  
BuildDockerimage:  
`dockerbuildxbuild-tgrowgraph/ontologycast:014.`

## ⚙️ Citation  
No citationprovided

## 👨‍💻 AdditionalNotes  
- JSONdocumentsmustcontain`text`field  
- Recursionlimitiscalculatedas`max_visists*estimated_chunks`  
- Defaultportis8979  
- Foldersstructureincludes`agent/`forworkfloworchestrationand`cli/`forscripts  

## 🔒 Security & Compliance  
- Usesenvironmentvariablesforcredentials  
- SupportssecuretriplestoreslikeFusekiwithauthentication  
- FollowsbestpracticesforLLMintegrationanddatahandling  

## ⛔ Limitations  
- RequiresLLMapikeyforOpenAIprovider  
- No defaultdescriptionavailable  
- Minimalcommunityactivity(stars=0)  

Thisprojectappeartobeanadvancedtoolforbuildingknowledgegraphsfromunstructureddatathroughastructured,ontology-drivenpipeline.