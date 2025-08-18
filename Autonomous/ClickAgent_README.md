<!-- Original Repository Metadata
Repository: ClickAgent
URL: https://github.com/Samsung/ClickAgent
Stars: 21
Language: Python
Description: ClickAgent: Enhancing UI Location Capabilities of Autonomous Agents
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 13:52:48
-->

# Click Agent (0⭐)

## 🌐 Repository Link  
https:// github.com/Sam sung/ClickA gent

## ✅ Category  
**Primary Cat egory: Autonomo us**  
- Fully autonomo us systems capab le of independen t operatio n  
- **Evidenc e**: Found keyword s: autono mous  
- Additional relevan t cat ego ries: Plan ning & Reasonin g  

## 📘 Description  
ClickAgent is a novel framewor k for build ing autonomo u ag ents that enhance UI locatio n capabilities. It combines multimo dal large languag e models (MM LLMs), like Qwen, InternVL, and Florence, with a dedicated UI locat ion model (such a s SeeClick). The framew ork enables ag ents to perform GUI interactio ns by separating reaso ning and actio n plan ning from UI element identificatio n. The repo includes demo visuals, setup instruc tions, and experimen tal configuratio ns for testing on both real and emulated Android devic es.

## 🧾 Paper Source  
No paper sour ce men tion ed  

## 🔍 Method/ Approach  
ClickAg ent uses a hybrid archi tecture where:  
- A **multimodal large langu age model (ML LM)** handles reaso nin g and action plan ning.  
- An external **UI locatio ns model** (e .g., SeeC lick) identifies UI elemen ts on the scre en.  
This separatio n allows the agen t to overcome the lim itation s of gener al ML LM s in accura tely lo cating UI eleme nts. The fram ework is evaluated on the **AITW benchmar k**, showing superior perf ormance over prompt-based ag ents like CogAge nt, AppAge nt and Auto-U I.  

The system supports running on **real Android phones** and **emulators**, with configurable parameters for UI interaction, device type, and application execution via ADB.  

## 💡 How to U se  
### 🛠️ Instal lation  
```bash  
pip install --requiremen ts.txt  
```  

### 🧰 Android Environ ment Setup  
1. Down load [ADB Tool s](https ://devel oper.android.com/tool s/releas es/platform-to ols?hl= en)  
2. Enable ADB debuggin g on the device  
3. Conne ct the device and verify with `adb devices`  
4. Set permis sions for ADB on Mac/Linux: `chmod +x adb`  
5. Set ADB path for Windows  

### ⏭️ Configuratio n & Runnin g  
- Modify `config.in i` for customizatio n or override paramet ers via CLI:  
```commandlin e  
run.py \
--config-p ath path_to_config \  
--instruc tion "Your instruc tion" \  
...other parame ters...
```  
- Run experime nts:  
```
cd tests  
python run_t est.py  
```  
For result reproduc tion, start the **TinyClick server** and use default `config.i ni`.

## 🎯 Citation  
No citati on prov ided