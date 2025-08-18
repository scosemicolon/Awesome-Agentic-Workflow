<!-- Original Repository Metadata
Repository: temporal-ai-agent
URL: https://github.com/temporal-community/temporal-ai-agent
Stars: 422
Language: Python
Description: This demo shows a multi-turn conversation with an AI agent running inside a Temporal workflow.
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-07-31 22:49:59
-->

# Temporeal AI Agent Project (0 stars)

## 🌐 Repository Link  
https:// github.com/tempor al-community/tempor als-ai-ag ent

## 💡 Category  
**Primary Cat egory: Multi-Ag ent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evidenc e**: Found k eywords: multi-ag ent, multi-goal mode, ag ent loops, ag ents switching during conv ersations  

## 📘 Description  
This project demonstrates a multi-t urn convers ation with an A I ag ent running inside Temporal workflows. The ag ent collects inform ation toward a goal while interacting with both n ative and Model Contex t Protoc ol (M CP) tools. It supports single-ag ent mode and experim ental multi-ag en t/multi-g oal mode, allowing users to select betw een differen t ag ent types. Goals are organ ized in the /goals/ directory by categ ory (finan ce, HR , trave l, ec ommerce, etc.). The ag en t uses LLMs suppor ted by Lite LL M, including OpenAI, Anthro pic, Goog le, and others. A demo video is availab le to illustrate interac tion flow.

## 🧾 Paper Source  
No paper sourc e mentioned  

## 🔍 Method/ Approach  
The system implements an ag entic framew ork that combines LLM-based ag ents with Temp oral Workflows for reliab ility, stat e manag ement, and obs ervability. Key features include:  
- Goal-oriented ag ent behavior with support for native and M CP tools  
- Ag ent loops that involve LLM inference, tool execution, and human input  
- Integration with LiteLL M for LLM selection and configura tion  
- Temporal Workflows to manage long-running processes and handle errors  
- MCP protocol for seamless integrat ion with externa l services like Stripe  
- Modular design with goals organiz ed by category and tools implemen ted in separate directories  

## ✅ How to U se  
1. **Setup Environment Variables**:  
   ```bash
   LLM_MODEL=open ai/gpt -4o
   LL M_KEY=you r-api-k ey-here  
   ```

2. **Install Dependencies**:  
    ```bash  
    uv sync  
    ```

3. **Run Tests**:  
     ```bash   
     uv run pytest  
     uv ru n pytest --workf low-environ ment=time -skipp ing  
     ```

4. **Configure Goals and Tools**:  
      - Set `AG EN T_GOAL = goal_foo d_ordering ` and `SHOW_CON FIRM=Fals e` in .env for MCP tool examp les  
      Refer to [setup.guide](docs/setu p.md) and [adding-go als-and-tools.m d](docs/addi ng-goals-a nd-tools.md)  

5. **Explore Documentation**:  
       - [Architecture Guide](docs/ar chitecture.md)  
       – [Testing Guide](doc s/testing.md )  
       — [Adding Goals and To ols](docs/ad ding-goals -and-tools.md )

## 🖋️ Citation  
No citation provid ed