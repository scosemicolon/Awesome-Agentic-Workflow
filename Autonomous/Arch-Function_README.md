<!-- Original Repository Metadata
Repository: Arch-Function
URL: https://github.com/katanemo/Arch-Function
Stars: 13
Language: nan
Description: The core repository for Katanemo's advanced function calling models with top-tier performance. Features three collections: Arch-Function (core function calling), Arch-Function-Chat (conversational), and Arch-Agent (autonomous workflows). Models range from 1.5B to 32B parameters with training/inference/deployment guides for vLLM, ollama, and SGLang.
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 18:51:37
-->

# Arch-Function (0⭐)

## 🌐 Repository Link  
https:// github.com/k atanemo/ Arch- Function  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
**Arch-Fuction** is a research anddevelopmentinitiativefocusedoncreatingstate-of-theartfunctioncallingcapabilitiesinlarge languagemodels. Theprojectaims tobuiltAI systemsthatcanseamlesslyunderstand,interpret,andexecutecomplexfunctioncallswithunprecedentedaccuracyandreliability. Itoffersmultiplemodelcollectionsdesignedforfunctioncallingtasks,includingbasefunctioncallingmodels,chat-optimizedmodels, andagenticmodels. Thecurrentreleaseincludesmodelsavailableinvarioussizes(1. 5B, 3 B, 7 B), withadditionalbreakthroughmodelspublishedonHuggingFace. The projectfeaturesaniconimageandlinks toHuggingFacemodels,Discordcommunity, andlicenseinformation.

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
Theprojectemploysadvancedlarge languagemodelsengineeredspecificallyforfunction callingtasks. These modelsaretrainedto understandcomplexfunctionsignatures,identifyrequiredparameters, andproduceaccuratefunctioncalloutputsbasedonnatural languageprompts. Theapproachfocusesonenhancingfunctioncallingperformance throughmodeloptimizations, includingdifferentmodelvariantsforvarioususecases such asconversationalfunctioncallingandmulti-stepworkflowautomation. ThesystemleveragesHuggingFacedeploymentformodelavailabilityandscalability.

## ✅ How toUse  
1. **Installation**: Download andinstalltheappropriate modelfromHuggingFacespace:  
   - [Arch-Function](https:/ /huggingfac e.co/collection s/katanem o/arch-func tion-6 6f 2 09 a6 93 ea8 df1 43 17 ad68 )  
   For example:  
```bash
pip install transformers
from transformers import AutoModelForCausalLM, AutoTokenizer
tokenizer = AutoTokenizer.from_pretrained("katanemo/A rch-Function -1. _5B")
model = AutoModelFo rCausal LM.from_pre trained("kata ne mo/Ar ch-Function_1. _
```

2. **Usage Example**:  
```python
input_text = "Call the 'get_weather' function with location 'New York'."
inputs = tokenizer(input_text, return_tensors="pt")
outputs = model.generate(inputs["input_ids"], max_length=100)
print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

3. **Deployment Options**:  
   Use the models via HuggingFacelibrary for local inference or integrate into applications using their API endpoints.

## ⚙️ Citation  
No citationprovided