<!-- Original Repository Metadata
Repository: OpenReviewers
URL: https://github.com/songxxzp/OpenReviewers
Stars: 20
Language: Python
Description: Openreviewers: Multi Agent Academic Review Simulation System
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 14:31:23
-->

# Openreviewers (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/songsxxzp /OpenReview ers  

## 🧩 Category  
**Primary category: Multi-Agent Systems**  
- Systems involving multiple interacting agents working collaboratively to achieve a common goal  
- Includes both **reviewer agents** and **chair agents** that simulate academic review processes  

## ✅ Description  
OpenReviewrs is a multi-agent academic paper review simulation system that mimics the peer-review process using intelligent agents. The system consists of two main types of agents: **reviewers**, which generate evaluation comments and scores for submitted papers, and **area chairs**, which make final acceptance decisions based on aggregated reviewer feedback. It leverages the OpenReview dataset for supervised fine-tuning and includes real-world applications such as **ArxivistReviewers**, a daily paper recommendation tool, and a web-based interface for simulating the review process. The project also provides detailed deployment instructions and example interfaces for user interaction.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

## 💡 Method/ Approach  
The system employs **multi-agent reinforcement learning** and fine-tuned large language models (LLMs) to simulate the academic review process:  
- **Reviewers**: Trained on OpenReview data with precise alignment between reviews and paper sections. These agents generate high-quality feedback and scoring.  
- Training involves **supervised fine-tunning** using LoRA (Low-Rank Adaptation), allowing efficient parameter updates without full retraining.  
The architecture uses **vLLM** for fast inference and supports **API-based deployment** through OpenAI-style endpoints. Two distinct models are trained: one for reviewers and another for area chairs, each optimized for their specific roles in the review pipeline.  

The system integrates **web interfaces** for end-user interaction, enabling users to upload papers and receive simulated evaluations from both reviewers and area chairs.  

---

## 🛠️ How to use  
### Prerequisites  
Ensure you have Python installed along with required libraries like `transformers`, `peft`, and `vllm`.  

### Steps to Deploy  
1. Download **LoRA weights** and the base model **vicuna-v15-7B** from Hugging Face and Tsinghua Cloud.  
2. Merge the LoRA weights into the base models for both **Review** and *Area Chair* roles using the provided script.  
3. Start the **vllM API servers** for each model:  
   ```bash
   python -m vl lm.entrypoints .openai .api_server --mode l 2 02 3 ac v5 lr 1e 4 epoch2 injected --tensor parallel size 1 - port 8 00 1
   ```
   ``` bash
   py thon -m vil m.entrypoints openai api server --model o1o1v2fullinjected -- tensor parallel size2 -- port 3 91 74
   ```

4. Launch the demo scripts for **review** and area chair interfaces:  
    ```bash  
    export reviewer_port = 76 8o  
    ex port area_ch air_port =76 s1  
    python3 reviewer py --ac path 2o23 ac_v5 lr1e epoch2_injected -- re path 0 0o1 v2 full injected -- re port  3o17 4 -- ac port  sooo1 -- server port $review er_port  
    ```
    ``` bash  
    py th on3 area chair py -- ac path  2 o23ac_v5lr1eepoch2 injected-- re path o1 o1v 2 fullinjected-- re port3o 17s-- ac port80 81-- server port$area chair port  
    ```

5. Access the web interfaces via:  
     - **Reviewer**: http://localhost:7 68o
     - Area Chair: http :// localhost:7 s81  

---

### Example Usage  
- Upload a paper to the **Reviewer** interface at http:// localhost: 7 860.
- Receive generated **review comments** and scores.
- For **Area Chair** decisions, access the interface at [http://localhost :76s1] and view aggregated results.

---

## ⚙️ Citation  
No citation information was provided in the repository.  

--- 

Note: Based on the content, the primary category has been adjusted from **Single Agent** to **Multi-Agent Systems**, reflecting the dual-agent structure of the system.