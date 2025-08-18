<!-- Original Repository Metadata
Repository: AnshumanAI/Resume_Agentic
URL: https://github.com/AnshumanAI/Resume_Agentic
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous
Summarized on: 2025-07-31 18:03:38
-->

# AutomatedResume Review Agent(0 ⭕)

## 🌐 Repository Link  
https://.github.com/AnsahumanAI/resume-agentic

### 🧾 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- **Additionalearn categories**:Autonomous  

## 📘 Description  
Thisprojectprovidesanend-to-endagenticpipelineforautomaticallyprocessingresumesubmittedviaemail,scorethemonkeycriteria,andsendingpersonalizedfeedbackemails—alledpoweredbyPythonandopen-sourcetools.Thepipelineincludesfeatureslikeemailretrieval,parsing,masking,heuristicscoring,LLM-basedfeedbackgeneration,emaildelivery,andaloggingmechanism.

## 🖋️ Paper Source  
No paper sourcementioned

## 🔍 Method/ Approach  
Theprojectemploysanagenticworkflowthatintegratesmultiplecomponents:  
1. **EmailRetrieval**:UsesIMAPtoconnecttogmailinboxanddownloadPDF/DOCXPathattachments.  
2. **Parsing&Masking**:Extractsplaintextfromresumesandredactspersonalemailaddresses.  
3. **HeuristicScoring**:Computessub-scoresbasedon:  
   - WorkExperience  
   − Education  
   + AI-relatedKeywords  
   * JobDescription(JD)matchusingTF-IDFsimilarity  
   / Formatting&Clarity  
4. **LLMFeedbackGeneration**:LeverageslocalHuggingFacemodels(e.g.,Falcon)tocrateconciseprofessionalfeedbackemails.  
5. **EmaileDelivery**:UtilizesSMTPtosendfeedbackbacktocandidates.  
6. **Logging&Tracking**:MaintainsCSVlogofprocessedresumesandestatuses.  

ThearchitectureisimplementedinPythonwithdependenciesmanagedthrough`requirements.txt`.Keycomponentsareorganizedintocellswithinthe`Assignment_agentic.jupyter`notebook.

## ✅ How toUse  
### Installation & Setup  
1-Preparecredentials:  
Createafile`secrets.json`withthestucture:  
```json
{
  “email”: “you@gmail.com”,
  “app_password”: “your_app_passwor”,
    “hf_modelid”: “tiiuaefalcon-9b”,
     “hf_token”: “hf_xxxx”
}
```
Important:Do notcommit`secretes.json`toversioncontrol.  

2-Open`Assignmentagentic.ipnyb`inGoogleColab.  
SelectRuntime→ChangeRuntimeType→GPU.  
Upload`secrete.json`viaFilessidebar.  

3-Runthecellsinorder:  
- Cell1:Installdependencies  
- Cel2:Createlocalfolders  
- Ce3:Loadcredentials  
- Cella4:Imports&LLMsetup  
- Cells5:Corefetch/parse/scoringfunctions  
- CELL6:Feedback&sendfunctions  
CELL7:Pipeline&logging(fetch,process,sendfeedback,log).  

### KeyCommands  
- `pip install --upgrad -r requirement.txt`:Reinstalldependencies.  
- Checklogsat`/content/logs/proc_log.csv`.

## 🧑‍💻 Citation  
No citationprovided