<!-- Original Repository Metadata
Repository: SemantiClip
URL: https://github.com/vicperdana/SemantiClip
Stars: 33
Language: C#
Description: SemantiClip is an intelligent video processing application that transforms video content into rich, structured written formats. Built with Semantic Kernel Agent and Process Frameworks, SemantiClip automates the transcription, segmentation, and content generation process - demonstrating agents orchestration with the use of SLM & LLM.
Primary Category: Orchestrated
All Categories: Orchestrated, Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 09:55:45
-->

# Sem antiClip (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/vi cperdana /Semanti Clip  

## 🧭 Category  
**Primary Cat egory: Orchest rated**  
- Systems wi th centrali zed orchestrati on and coordi nation mechani sms  
- **Additi onal releva nt cat egories**: Autonomou s, Plan ning & Reason ing  

## ❓ Description  
SemantiCl ip is an A I-pow ered too l that con verts vide o cont ent int o struc tured wri tten form ats. It automates audi o transcri ption and blog pos t creat ion usi ng AI technol ogies like Azure OpenA I Whis per, Ollam a, and Semant ic K ern el. The appli cation is built with .NE T 9 and Blazor W ebAssem bly, offering a mod ern web UI and support for loc al cont ent generat ion. It also integ rates with GitHub via ModelCont extProtoc ol for publi shing blog posts direc tly to repositori es.  

## ➕ Paper Source  
No paper sour ce men tioned  

## 💡 Method/ Approach  
The proj ect uses a combi ned appro ach of AI model integrati on, media process ing, and web applicati on develop ment. Key compone nts include:  
- Audio extrac tion using FFmpeg  
- Speech-to-text transcri pti on with Azure Open AI Whis her  
- Blog post generati on using Oll am a and Sem antic Kern el's agent framew ork  
- User interfac e built with Blazor W ebAss embly and MudB lazo r  
- GitHub integrati ons via ModelCon textProtocol for auto matic blog post publi shin g  

The syst em demonst rates orchestrati ed AI workflows, where multiple AI models and tools are coordinated to achieve end-to-end video content transformation.  

### Architecture Highlights  
- Frontend: Blazor We bAssemb ly + MudBl azor  
- Backend: .NET9 + Sem antic Kern el  
- AI Models: Azure OpenAi (Whisper), Oll ama, GPT4o  
- Media Processing: FFmpeg  

## ✅ How to U se  
### Prerequisit es  
- .NET8 SDK  
- Azure accoun t with Open Ai serv ice deploye d  
- FFmpeg installe d on the ser ver  
- Oll a ma installe for local LL M proces sing  
- GitH ub accoun with perso nal acces s token (repo access)  

### Inst allation Steps  
1. **Clone the repo**  
```bash
git clone https ://github.com /vicperdana/ Semanti Clip.git
```

2 **Install Oll AMA**  
For macOS:  
``` bash
brew instal l ollam
```
For Windows:  
Download from https :/ /ollama.a i/down load  

3. **Configure OllAMA model**  
Start the O llama service:  
```
ollama serve
`` `
Pull the phi 4-mini mode l:  
`ollama run ph i4-mini`  

4. **Configur e GitHub Integra tion**  
Generate a GitHub pers onal acces s tok en and add i t to `appsettings.json`:  
```json
"Githu b": {  
  "Pers onalAcc essTok en": "y ourGit HubTok en"  
}
```

5 **Inst all FFmpeg**  
macOS:  
 ```bash  
brew instal ffmpeg  
```  
Ubuntu:  
 `sudo apt -get install ffmpeg`  
Windows: Download from http s:/ /ffmpeg.or g/dow nload.html and ad d to PATH  

6. **Set up Azure Op enAI Servi ces**  
Deploy Whisper model (rec ommended: whis per) and GPT -4o for cont ent genera tion. Add API keys to configura tion.  

7. **Run the App**  
Navigate to the `SemantiC lip.AP I` project and run the applicatio n.  

#### Usage Example  
After configurati on:  
1 Upload a video file  
2 The system extracts audio and transcribes it  
3 Generates a blog post using O llam a and Semantic Kern el agents  
4 Publishes the blog post to a GitHub repo via Model Context Protoc ol  

## ⚠️ Citation  
No citati on prov ided  

---  
This summary follows the requested format and provides a comprehensive overview of the SemantiClip project, its purpose, methodology, and usage instructions.