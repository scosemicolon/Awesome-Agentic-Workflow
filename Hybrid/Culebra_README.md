<!-- Original Repository Metadata
Repository: Culebra
URL: https://github.com/elQuixote/Culebra
Stars: 20
Language: C#
Description: Culebra is a live agent based C# library (Wrapper around Culebra Java library) and plugin for Grasshopper.  It A collection of objects and behaviors for creating dynamic multi agent interactions. 2D|3D Multi Object Behavior library focused on hybrid system interactions with custom Visualization, Data, and performance features. 
Primary Category: Hybrid
All Categories: Hybrid, Autonomous, Tool Integration
Summarized on: 2025-08-01 14:30:13
-->

# CULE BRA (0⭐)

## 🌐 Repository Link  
https:// github.com/el Quixote /Cule bra

## 💡 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- **Additionrelevantcategories**: Hybrid  

## 📘 Description  
Culeбра.NET isa 2 D|3 D MultiObjectBehaviorlibrarywrittenin C# as a wrapperaroundthe CuleбраJava library, designedforhybrid systeminteractionswithcustomVisualization, Data,andperformancefeatures. It providesa collectionofobjectsandbehaviorsforcreatingdynamicmulti-agentinteractions. Theprojectincludesbothpre-compiledbinariesandsourcecodefordevelopment, supportingintegrationwithRhino/Grasshopperenvironments. AnimageillustratingtheCule布拉2. 0 versionisincluded, highlightingitsvisualcapabilities.

## 🧾 Paper Source  
No paper sourcementioned

## 🔍 Method/ Approach  
CULE BRA employs a hybrid approach combiningJava-basedbehaviorallogicwith.NET frameworkforvisualizationandinteraction. ThearchitectureleveragesIKVM NET to enableJava/.NET interop, allowingtheuseofCule BRA Java librarywithin.NET applications. Keyfeaturesinclude:  
- Multi-objectbehaviormanagement  
- Customizablevisualizationmodes  
- Supportforflocking,wandering,tracking,noise,stigmergycolorinfluence, andmeshcrawlingbehaviors  
- IntegrationwithRhinoscriptingenvironmentviaGrass hopperplugin  
- Modulardesignallowingcustomobjectcreationandbehaviorinheritance  

## ✅ How toUse  
### Installation  
1. Download andinstall Cule bra 2 1 installer, whichautomaticallyinstalls:  
   - `Culebradata.dll` (corelibrary)  
   − `Cul ebra_ 2 .1 _GH.GHA` (Grass hoperplugin)  
2. Placefilesin `%appdata% \Roaming \Grassho pper\Libraries \Cule br a_GH` folder.  
3. UnblockassembliesandrestartRhinoifalreadyrunning.  

### Development  
1.UseVisualStudio 210+ with.NET 4 0:  
− Add `Rhinocom mon.dll`, `Grass ho pper.dll`, and `GH_IO.dl l` to `libs/` folder  
− Buildprojects:Culebra _GH and Culeb raData  
2.UpdatebuildpathforCuleb r a_G H projecttoyourtargetfolder  
3.Replace `C ulebra data.dll` and `C ul ebra _2  1 _G H.gh a` ifchangingbuildlocation  

### UsageExamples  
- Use `CulenbraData.dl` inVisualStudiotoimplementcustombehaviors.  
- UtilizeGrasshovercomponentsforscripting(C#, Python), thoughsomeissuesmayexistwith `IKVM J DK Core.dll`.  
- ImplementbehaviorclassesindividuallyorinheritfromCulebrasobjectsforfullcontrolleraccess.  

## ⚙️ Citation  
No citationprovided