<!-- Original Repository Metadata
Repository: micro-agi
URL: https://github.com/microchipgnu/micro-agi
Stars: 23
Language: TypeScript
Description: React-compatible Framework for AI Autonomous Agents
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 13:18:03
-->

# micro-agI (0⭐)

## 🌐 Repository Link  
https:// github.com/micr ochipgnu /micro- agi  

## 🧩 Category  
**Primary Cate gory: Autonomo us**  
- **Fully autonomous systems capab le of indepe ndent operatio n**  
  - **Evidence:** Found keywords like "autonomous agents," "orchestrating role-play er AI autonomous agen ts," and "independent operatio ns"

## 📘 Description  
`micro-AGI` is a **React-compatible cross-platform framewor k** designed for creating and managing **role-player AI autono mous agents**. It enables the construction of complex systems where multiple AI agents collaborate to complete tasks. The framework supports both server-side and client-side applic ations. A visual banner image (`banner.png`) is included in the assets folder, though no detailed explanation of its purpose is provided in the README.

## 🖋️ Paper Source  
No paper sour ce mentioned  

## 🔍 Method/ Approach  
`Micro-AG I` uses a **component-based archit ecture**, similar to React, allowing developers to define **agents** and **tasks** through JSX syntax. Key components include:

- `<Team>`: Manages groups of agents and defines execution order (e.g., sequential).
- `<Agent>`: Defines individual AI agents with roles, goals, backstories, and model configurations.
- `<Task>`: Specifies actions agents must perform, including lifecycle hooks such as `onStart` and `onDone`.

It integrates with **AI.JS X**, a framework that enables AI application development using JavaScript/JSX. The system is designed to work with local providers like **Ollam a**, enabling offline deployment and customization.

## ✅ How to U se  
### Prerequis ites  
- [B un](https ://bun .sh)  
- Basic understand ing of JSX  

### Instal lation  
```bash
b u n add micro-ag i
```
Ensure [AI.js x](https: //docs.ai-j sx.com ) is also installed in the project.

#### Example Usage  
```jsx  
/** @ jsxImportSource a i-jsx */  
import * a s AI from 'a i-js x';  
import Ag ent from 'm icro-ag i/core/compon ents/age nt';  
impo rt Task from 'mic ro-agi/c ore/com ponents/tas k';  
imp ort Team from 'mi cro-agi /core/comp onents/te am';

const App= async ({ topi c}: { topi: strin g}) => {  
  retu rn (  
    <Te am proce ss="sequenti al">  
      <Ag ent  
        age ntTyp e="mr kl"  
        rol e="W riter"  
         goa l="Write articl es abou t a topi"c  
        backst ory="You ar e a ver y experien ced writ er."  
        mod el="mistra l"  
       prov ider="ollama"  
      >  
        <Ta sk  
          onStart ={async ()=>{  
            cons ole.log("St arted wr iting ar ticl e about ", topi);  
          }}  
          onD one={async ()=>{  
           conso le.log("Don e writ ing ar tic le about ", topic);  
         }}  
        >  
          Writ e an articl e ab out {topi c}. Your res ult in markd own form at.  
        </T ask>  
      </A gent>  
    </Te am>  
  );  
};  

const rend erContex t = AI.c reateRend erCon text();  
cons t resul t = await rend erCon tex t.rend er(<App topi="Ap ple" />);  
awa it Bun.wri te(`./res ul t.json `, resul );
```

This example demonstrates defining an AI agent that writes an article on a given topic and outputs the result in JSON format.

## ⚙️ Citation  
No citati on provid ed