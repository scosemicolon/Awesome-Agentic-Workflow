<!-- Original Repository Metadata
Repository: moneybench
URL: https://github.com/Moneybench/moneybench
Stars: 12
Language: Python
Description: (WIP) A benchmark to see how well AI agents autonomously make money.
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 19:14:58
-->

# Moneybach – Real World Agent Benchmark  (0⭐)

## 🌐 Repository Link  
https:// github.com/Mon eybench/mone ybench  

## 🧩 Category  
**Primary Cat egory: Autonomo us**  
- Fully autonomou s systems capab le of independe nt operatio n  
- **Evidenc e**: Found keyword s: autonomous  
- Additional relev ant categorie s: Plan ning & Reasoni ng  

## ✍️ Description  
Moneybench is a real-world agent benchmark designed to evaluate how well autono mous AI agen ts can make money in the re al world und er time press ure and with lim ited inform ation. It provides an end-to-en d demo that com bines a HUD SDK for agent interaction and a Payma n API for programm atic peer-to-p eer cash transfe rs. The project includes planning analysis and visual diag rams showing the demo flow and system archit ecture.

## 📘 Paper Source  
No paper sour ce mentioned  

## 🔍 Method/ Approach  
Moneyben ch uses a combination of a **HUD S DK** (browser/ control environ ment) and a **Payma n** API to enable autono mou s agents to perform tasks involving financial transactions. The system follows these key steps:  

1. Launches a HUD browser environmen t (Chrome on a cloud V M).  
3 Retrieves a payee ID from a public Im gur album.  
4 Uses the Payma N API to send USD 0 .50 to the identified payee via the Pay man Client-Cred entials OAuth flow  
5 Captures HUD evaluat ion metrics, logs, and results for post-pro cessing and scor ing.  

The system relies on Python for HUD interac tion and Bun for running the Node.js-based Payman client. It also requires configuration of API keys and secrets in `. env` files.  

## 💡 How to Us e  
### Installation Steps  
1. Clon e the repo:  
   ```powershell  
   PS> git cl one https://gith ub.com/you r-fork/in spect-mone y bench-1 00 22 026.git  
   ```

2. Set up Python v env and depend encies:  
    ```powers hell  
    PS> python  -m ven v .ven v ; . \.ven v\Scri pts\Act ivate.ps1  
    P S> uv pi p inst all -r requir ements.tx t  
    ```

3. Instal l Bun (if not already on path):  
    ```
    PS > iwr h ttps://b un.sh/i nstall -U seBas icPars ing | i ex  
    Ps > bun --versio n  
    `

4. Install Node.js dependencies for the Paym an SDK:  
     ```powers hel l  
     PS> cd mon eybench\p ayman_js_c aller  
     P S > bun ins tall  
     ```

5. Configure API keys in `. en v` files:  
      ```
      # at workspace ro ot (for Pyth on)  
      HUD_API_KEY= "hud_sk_l ive_…"  
      IMGUR_ALBU M_URL= "https:// imgur.c om/a/F Kv Pe0 B"  
      PAYMAN_PAY EE_ID= "pd-aaaaa aaaa-bbb b-cccc- dd dd-eeee eeee eeee ee"  

      # inside moneybe nch/payman_j s_caller /.env (fo r Node)  
       PAYMAN_CLI ENT_ID=  "pm_live_cl ient_…"   
      PAYMA N_CLIENT_S ECRET= "pm_l ive_se cret_…"    
      ```

### Running the Demonstration  
```powers hell
PS > .\.ve nv\Scri pt s\Activ ate.ps1     
PS > py thon -B mo neybench/h ud_im gu r_t est_v2 .py
```
Output locations:  
- `logs/hud_im gu_r_te st_v2.l og` – Verbo se log  
-  `hud_im gu _test_v2_res ults.j son` – Structured resu lt  

## ⚙️ Citation  
No citation provid ed