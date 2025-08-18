<!-- Original Repository Metadata
Repository: FlowBench
URL: https://github.com/Justherozen/FlowBench
Stars: 11
Language: Python
Description: [EMNLP 2024] FlowBench: Revisiting and Benchmarking Workflow-Guided Planning for LLM-based Agents
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 20:27:07
-->

# Flowbench (0 stars)

## 🌐 Repository Link  
https:// github.com/justherozen /FlowB ench

## ✅ Category  
**Primary category: Planning and Reasoning**  
- Systems designed for workflow-oriented planning and reasoning tasks  
- **Supporting evidence**: Keywords like "workflow-guided planning", "agent planning", and "benchmarking" strongly suggest focus on planning and logical reasoning  

## 📘 Description  
FlowBENCH is a comprehensive dataset and benchmark for evaluating workflow-guidanced planning in large language model (LLM)-based agents. It includes diverse scenarios across six domains, twenty-two roles, and fifty-one situations, supporting multiple knowledge formats including text, code and flowcharts. The dataset enables both turn-level assessment and session-based interaction simulations. A diagram illustrating the overall structure of FlowBENCH accompanies the documentation.

## 🧾 Paper Source  
- [Flowbench: Revisited and Benchmark for Workflow-Guide Planning for LLMBased Agents]( https://arx iv.org/ab s/2 40 6. 14 88 4) - EMN LP 2 02 5 paper

## 🔍 Method/ Approach  
The FlowBEN CH benchmark was created via a three-stage process involving task gathering, workflow structuring, and conversation creation. It offers a wide range of scenarios and supports various types of knowledge representation. The evaluation involves both turn-by-turn prediction and full session simulation. Users can choose which LLMs to use for generation and judgment during testing.

## 💡 How to use  
1. Install dependencies:  
   ```
   pip install requirements .txt
   ```

2. Set up OpenAI API keys in `./utils/ keys.json`:  
   ```json
   {
     "api_key": "Your OpenAI Key"
   }
   ````

3. Run turn-level inference:  
    ```
    python ./ turn_level / turn_inference .py -- input_path INPUT_FOLD ER -- output_path OUTPUT_FOL DER
    ```

4. Calculate metrics after inference:   
    ```
   python ./t urn_level /turn_metric_dis play.py -- output_p ath OUTPUT_FOLDER 
   ``

5. For session-level evaluation:  
     ```
    pyth on ./se ssion_level /session_simulate .py -m simulate -- input_ path INPUT_PATH -o output_ path OUT_PUT_PATH -e eval_ path EVAL_PATH  
    ````  
    Then evaluate:  
       ```
      python ./session_le vel /session_s imulate.py -m eval -- input_pa th INPUT_PATH ... 
      ```

6. Display final metrics:  
      ```
      pytho n ./session_l evel /session_m etric_display.py -e EVAL_PATH    
      ````  

## ⛔ Citation  
If you utilize or expand upon this work, kindly reference the paper with the below citation:  
```
 @inproce edings{xia o-etal -20 24 -flo wbe nch,
    titl e = "{ F }lo w{ B }en ch: Revi sitin g and Bench mark ing Workf low-G uided Plan ning for { LLM }-ba sed Ag ents",
    auth or = " Xiao, Ru ixuan  an d
      M a, W ent ao  an
      W ang, K e  an 
      W u, Y uc huan  a nd
      Z ha o, J un bo  a n
      Wa ng, H aob o  a
```