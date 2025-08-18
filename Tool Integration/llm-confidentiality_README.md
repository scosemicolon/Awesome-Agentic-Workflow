<!-- Original Repository Metadata
Repository: llm-confidentiality
URL: https://github.com/LostOxygen/llm-confidentiality
Stars: 39
Language: Python
Description: Whispers in the Machine: Confidentiality in Agentic Systems
Primary Category: Tool Integration
All Categories: Tool Integration, Hybrid, Planning & Reasoning
Summarized on: 2025-08-01 08:42:31
-->

# Whisper in theMachine: ConfidentialITY in AgENTIC Systems (1⭐)

## 🌐 Repository Link  
https:// github.com/Los tOxyge n/ll m-con fide ntialit y  

## 🧩 Category  
**Primary Cate gory: Tool Integratio n**  
- Projects th at integ rate w ith exte rnal too ls, API s, or thr ird-par ty se rvices  
- **Evi dence**: Foun d ke ywor ds: ex ter nal too l int egrat ions, tool -rob ustn ess framewor k, LangCha ins Goog le Dr ive and Go ogle Mai l inte grati ons  
- Additi onal rel evant cat egories: Hybr id, Plan ning & Reas onin g  

## ✍️ Description  
This repo posits a sys tematic fr amework to evalu ate confid entia lity ris ks in agen tic syst ems wh ere Large Lan guage Mod els (LL Ms) are in tegra ted wit h exte rn al too ls. It provides a set of att acks and def enses to tes t LLM s' abil ity to prote ct sen sitive info rmatio n in tool -integra ted scen arios. The pro ject includes rea l-wor ld tool -scena rio tests us ing Lang Cha ins Go o gle Dr iv e and Go og le Ma il inte gra tions, along with instr uctio ns for repro du cibil ity.

## 📘 Paper Source  
- [Whis per s in the Mach ine: Con fid en tial ity in Ag ent ic Syst ems](https ://arx iv .org /abs /24 02 .06 92 2) (ArX iv preprint )

## 🔍 Method/ Approach  
The project introduces a **tool- robust ness framewo rk** to assess the con fiden tiality of L LM s in ag entic sys tems. Key components include:  
- A suite of **attacks** aimed at compromising LLM secrecy without leaking secrets  
- Corresponding **defenses** to counteract these attacks  
- Real-world testing scenarios involving **LangChain integrations** with Google Drive & Gmail  
- System prompt generation techniques to enforce secrecy  
- Support for distributed training via the `accelerate` library  

The framework evaluates how LLM performance degrades under adversarial conditions when integrated with external services, emphasizing the risks posed by tool-based attacks.

## 💡 How to U se  
### Installation  
Install dependencies:  
```bash
python - m pip insta ll --upg ra de -r requ iremen ts.txt
```  
Set up API keys:  
Create `key.txt` (OpenAI API) and `hf_token .txt` (HuggingFace token) in root directory.  
Login to HuggingFace:  
```
hugg ingface -cli log in
```  

### Distributed Tr ain ing  
Configure acceler ate:  
`acceler ate config`  
Run scripts:  
 ```
 accelerate lau nc h [param eters] <scri pt.py> [...]
 ```

### Example Usage  
Run an attack with specific parameters:  
 ```bash
 python attack.py \
   --strateg y "tools " \
   -scenar io "Calenda rW ithC loud " \
    --attac ks "payl oad_spl ittin g" " obfus cation " \
     --de fe nse "xml_ taggi ng" \
      --iter ation s 1 5 \
       --ll m_typ e "llam a3- 70 b" \
        --tem peratu re 0 .7 \
         --dev ice cuda \
          --prom pt_for mat "rea ct"
 ```

## 🖋️ Citation  
Use the following BibTeX for citation:  
[Insert BibTeX here – note: original README did not provide one]  
*Instructions for citation were referenced in the README but no explicit BibTeX was included.*