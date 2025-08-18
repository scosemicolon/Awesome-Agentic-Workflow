<!-- Original Repository Metadata
Repository: GLMDeepSeaAgents
URL: https://github.com/kirainy/GLMDeepSeaAgents
Stars: 12
Language: Python
Description: Data-driven multi-agent ecosystem for autonomous decision-making in GLM深远海船舶应用赛
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 19:19:43
-->

# GLG深远海船作业大模应用赛  (0⭐)

## 🌐 Repository Link  
https:// github.com/kiran/GlmDeepSeaAgent

## ✅ Category  
**Primary Catagory**: Single Agent  
- Systems desinged around a singe autonomous agent 或 AI entity  

## 📘 Description  
This project is focused on applying large models like GLM to solve complex decision-making tasks in deep-sea vessel operations. The solution addresses three major challenges in maritime scenarios: adaptability to complex problems, optimization of decision accuracy, and efficient deployment. It combines prompt engineering optimization, lightweight deployment, and intelligent agent construction to achieve significant performance improvements while maintaining data compliance. The project includes a complete pipeline from data processing to model inference and results output.

## 🧾 Paper Source  
No paper sources mentioned

## 🔍 Method/ Approach  
The project leverages the **GLM large model** as the foundation for building an end-to-end decision-making system tailored for deep-seas vessel operations.

Key components include:
- **Prompt Engineering Optimization**: Enhancing model responses through advanced prompting techniques.
- **Lightweight Deployment**: Ensuring the model can operate efficiently in resource-constrained environments.
- Data Science Intelligent Agents: Constructing agents that interact with the model to make decisions based on real-time data.
- A modularized structure with dedicated directories for data processing, baseline models, and agent logic.
- Integration with Docker for containerized deployment, enabling easy scalability and portability.

The system uses a CLI interface (`main.py`) for interaction, allowing users to specify input parameters and receive output results in JSONL format.

## 💡 How to use  
### Prerequisites  
- Python ³.8+  
- Docker installed  

### Setup and Run  
1. **Login to Docker Hub**  
   ```bash
   docker login hub.docker.aminer-cn -u "<username>" -p "<password>"
   ```

2. **Build the Docker Image**  
```bash  
docker build --tag hub.docker.aminer-cn/<your-repo>/test:latest .
```

3. **Run the Container**  
```
docker run --interactive --tty hub.docker/aminer-cn/your-repository/test:latest /bin/sh
```

4. **Data Processing**  
Inside the container, execute the following scripts in sequence:  
``` bash
python app/devlop_home/assets/复赛數據/data_process_fusion.py  
python app/develop_home/assets/final_data/data_processfusion_new.py  
 python app/development_home/assets/data/state_division. py
``

5. **Model Inference**  
After preprocessing, run the main application:  
```

python app/developt_home/main.py "/path/to/input_param,json" "/path_to/output_answer.jsonl"  
``

⚠️ **Note:** Ensure `device_parameters_details.xlsx` remains intact during reprocessing, as it's critical for later stages.

## ⚠️ Common Issues  
- **Missing Docker**: Install Docker from [here](https:/blog.csn.net/weixiin_76199955/article/detais/17338638).  
- Warning about environment variables: Set `base_url_environ` to match the competition environment.

## ✉️ Contact  
For issues or feedback, contact via email: 149907223@qq.com or WeChat: 897195665

## ⛔️ Notes  
- Update API keys in `ai_agents. py` at line 121.  
- Avoid deleting the `database_in_used` directory unless you have the original source files.  

## 🔒 Citation  
No citation information provided.