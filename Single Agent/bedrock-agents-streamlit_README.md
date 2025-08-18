<!-- Original Repository Metadata
Repository: bedrock-agents-streamlit
URL: https://github.com/build-on-aws/bedrock-agents-streamlit
Stars: 126
Language: Python
Description: Creating Amazon Bedrock agents with Streamlit Framework 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 02:14:15
-->

# SetupAmazonBedrockagent,knowledgebase,andactiongroupwithStreamlit(0⭐)

## 🌐 Repository Link  
https:// github.com/build -on -aws /bedrock -agents -streamlit  

## 🧩 Category  
**PrimaryCategory:SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
ThisprojectguidesusersinsettingupanAmazonBedrocksingleagentwithaknowledgebaseandactiongroup,whichcancreateinvestmentportfoliosbasedonspecificparametersandanswerquestionsaboutFederalOpenMarketCommittee(FOMCreports).TheprojectusesStreamlitfortheuserinterfaceandincludesstepsformanuallyconfiguringresourceslikeS3buckets,Lambdafunctions,andaCloudFormationtemplateforInfrastructure-as-_Code(IaC)solution.TheREADMEcontainsadetailedsetupprocesswithdiagramsandcodeexamples.  

## 💡 PaperSource  
No papersourcementioned  

## 🔧 Method/ Approach  
TheprojectemploysanAmazon Bedrockagentconfiguredwitha knowledgebase andactiongroup toperformtasks such as generating investment portfolios and answering FOMC-related questions. It leverages AWS services including SaaS, Lambda functions, and S3 storage. The Streamlit application provides a frontend interface for interacting with the agent. The setup involves creating S3buckets, configuringLambdafunctions, definingactiongroups, and deploying the agent using either manual console configuration or AWS Cloud Formation templates.  

Key components include:  
- **KnowledgeBaseSetup**: UsingPDFdocumentsfromFOMCreportsto populate the knowledgebase.  
- AWS Services Integration: Utilizes Amazon BedRock, SaaS (Simple Storage Service), Lambda, CloudFormation, and Streamlit.  
-The Streamlit app allows users to interact with the BedRock agent and test its functionalities.  

The project emphasizes infrastructure deployment and integration between various AWS services to enable a functional AI-driven application.  

### Code Highlights  
- `curl`: Commands to download PDF documents into local directories.  
Example:  
```bash
curl https:// raw.githubusercontent.com /build -on- aws /bed rock -agents- streamlit /main /S3docs /fomc minutes20 23 02 01 .pdf -- output ~/Documents /f omc minutes 2 22 3 21 . pdf
```

## 🛠️ How toUse  
1. **Prerequisites**:  
   - Active AWS account  
   Ensure familiarity with AWS tools like Bedrock,S3,Lambda, andCloud9.  

2. **Setup Steps**:  
- Create S3_buckets for storing domain data (e.g., `knowledge base-bedrock -agent-{ alias }`).  
- Download FOMCreportedocumentsusing`curl`commands (see above).  
- ConfigureLambdafunctionstohandleactions.  
Set up the Bed Rock agent and define action groups.  
Create an alias for easier access.  
Test the knowledge-based queries and agent responses.  
Optionally, deploy the Streamlitapp on an EC2 instance.  

3. **OptionalDeployment**:  
Use the provided AWS Cloudformation template to automate resource creation.  

4. **Testing**:  
Run tests for both the knowledge database and the Bedrocks agent to ensure correct functionality.  

5. **Cleanup**:  
Remove created resources to avoid unnecessary charges.  

6. **Security**:  
Ensure proper IAM roles and permissions are assigned during setup.  

7. **EmailFunctionality**:  
Note that while the project includes an email setup, it's not fully implemented.  

8. **StreamlitApp**:  
Deploy the Stream lit app on EC 2 (optional) for interactive UI testing.  

9. **RegionConsideration**:  
Make sure all resources are created in the us-west- 2 region unless otherwise specified.  

10.Documentation:  
Follow the detailed steps outlined in the README for full implementation.  

---

## 📘 Citation  
No citationprovided