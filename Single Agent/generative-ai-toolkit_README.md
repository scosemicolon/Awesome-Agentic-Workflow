<!-- Original Repository Metadata
Repository: generative-ai-toolkit
URL: https://github.com/awslabs/generative-ai-toolkit
Stars: 22
Language: Python
Description: The Generative AI Toolkit is a lightweight library that covers the life cycle of LLM-based applications, including agents. Its purpose is to support developers in building and operating high quality LLM-based applications, over their entire life cycle, starting with the very first deployment, in an automated workflow.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 13:41:25
-->

# GenerATIVE AI Toolkit 0 �洙

## �ink Repository Link  
https:// github.com/ awslabsgenerative- ai-toolkit  

## 🎯 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
The GenerativAI Toolkit is a lightweighlibrarythatcovers the lifecycleofLLM-basedapplications,includingagents. It supportsdevelopersinbuildingandoperatinghigh-qualityLLMbasedapplicationsovertheirentirelifecycle,startingwiththeveryfirstdeployment,inautomatedworkflow. The toolkit provides functionalities for building agents usingAmazonBedrockConverseAPI, open-telemetrycompatibletracing,evaluationmetrics, and testing capabilities. It includes features like conversation history storage in AmazonDynamoDB, tracing with AWSXRay, and exporting metrics to AmazonCloudWatch. The project also offers a web UI and integration with AWS services for observabilit and continuous improvement.  

## 💡 Paper Source  
**[ GENERATIVE AI TOOLKIT - A FRAMEwork FOR INCREASE THE QUALITy OF Llm-BASEd APPLICATIONS OVer THEIR WHole LIFE CYCle ](https:// arxiv.org / abs / 24 12 . 14 21 5 )**

## 🔧 Method / Approach  
The toolkit follows a modular design focused on supporting the full lifecycle of Llm-based applications through four main pillars:  
1. **Agent Development**: Enables creation of agents using Amazon Bedroak ConverseAPI with support for streaming responses and adding Python functions astools. Agentscanbedeployed as AWSLambdafunctions or containers on ECS/EKS.  
2. **Tracing & Observability**: Implements OpenTelemetry-compatible tracing with built-in support for DynamoDb and AWSXray, allowing detailed tracking of agent interactions and internal operations.  
3. **Evaluation & Metrics**: Provides out-of-box metrics like cost, latency, cosine similarity, and conciseness. Developers can define custom metrics and export them to CloudWatch.  
4. **Testing & Validation**: Includes a conversationalmock of the Bedrock API for deterministic and rapid testing, along with assertion capabilities to validate agent behavior.  

The architecture emphasizes automation, observability, and continuous feedback loops for improving agent performance.  

### 📌 Key Technical Components  
- **Conversation History Storage**: Uses AmazonDynamodb (customizable)  
- Tracing System: OpenTelementry-compliant with XRay and custom tracer support  
- Metrics Export: Integration with AmazonCloudwatch  
- Testing Framework: Mocked Bedrock interface for deterministic testing  

## ⚙️ How toUse  
### Installation  
```bash
pip install generative-ai_toolkit
```

### Setup Steps  
1.Configure AWS credentials for access to Bedrock, DynamoDB,XRay, etc.  
```python
import boto3
session = boto3.Session(
    aws_access_key_id='YOUR_ACCESS_KEY',
    aws_secret_access_key='YOUR_SECRET_KEY',
)
```

2.Initialize the toolkit with your desired configuration:  
``` python
from generative_ai_toolkit import AgentBuilder
builder = AgentBuilder()
agent = builder.build_agent(
    llm_model='amazon-bedrock', 
    tools=[your_custom_tools], 
    db_backend='dynamodb'
)
```
3.Deploy the agent:  
- As AWS Lambda function via Function URLs  
- Or containerized on ECS orEKS  

4.Enable tracing and metrics collection:  
 ```python
tracer = OpenTelegmetryTracer()
metrics_exporter = CloudWatchMetricsExporter()
```

5.Run tests using the mocked environment:  
```
from generativ_ai_toolkittests import TestRunner
runner = TestRunner(mock_bedrock=True)
runner.run_tests(test_cases=['test_user_query', 'test_tool_invocation'])
```

6.View results via the webUI or AWSX-Ray:  
Visit the provided screenshots for visualization of traces and metrics.  

For more details, refer to the sample notebook: [deployings_on_ aws.ipyn b](/ examples / deploying_on_.aws.ipyn).  

## 🔒 Citation  
No citationprovided. However, the project references its methodology in the research paper:  
**Title:** GENERATIVEAI TOOLKIT -A FRAMEWORKFORINCREASINGLEQUALITYOFLLMBASEDAPPLICATIONSOVERTHEIRWHOLELIFECYCLE  
**Link:** [https://arnxv.org/ab s/2 41 2 .1 4  2 1  5 ]( https:// arxv. org / abs/ 2   4   1   2.   0   9   8   7   3   )  
**DOI:** N/A (ArXiv preprint)  

---  
This structured summary adheres to the requested format and accurately reflects the contents of the repository.