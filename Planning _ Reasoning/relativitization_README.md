<!-- Original Repository Metadata
Repository: relativitization
URL: https://github.com/Adriankhl/relativitization
Stars: 26
Language: Kotlin
Description: Turn-based strategy game / agent-based simulation framework / social model in 4D relativistic spacetime
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 12:03:43
-->

# Rel ativitization(0 ⭕)

## 🌐 Repository Link  
https:// github.com/ Adriank hl/ relativitizat ion

## ✅ Category  
**Primary Cat egory: Planning&Reasoning**  
- Systems focu sed on plan ning, reason ing, and logi cal decisi on-mak ing capab ilities  
- **Evi dence**: Found keyword s: strateg y, simul ation framewor k, agen t-bas ed mod el  

## 📘 Description  
Relativ itization is a turn-ba sed strate gy gam e/agen t-ba se d simulati on framewo rk/social model set in  4 D, relativist ic spac etime. It aims to incorp orate spe cial re lativity into gam e mec hanics, offering both an interactive experience and a flexible platform for building other games and agent-based simulations. The project includes multiple modules for different aspects of the game and simulation framework, along with documentation resources.

## 🧾 Paper Source  
No paper sour ce men tioned  

## 🔍 Method/ Approach  
The project employs a modular architecture composed of several submodules:  
- `univer se-core`: Core 4-D relativistc agent-based simulatio n framew ork  
-`universe-game`: Game mecha nics depend ing on `uni verse-core`  
- Simulati ons: Command-line tool for running simulations, depend ing o n `unive rse-core` an d `univers e-game`  
 - `univ erse-ser ver`: Server to run th e game  
 -`univ ers e-clie nt`: Non-GUI fu nctions for game cli ent  
 - GDX modules (`gdx-c ore`, `g dx-deskt op`, `gx d-andr oid`) for GUI implementation using LibGDX  

The framew ord supports turn-based strateg y gam es with relativist i c physics, enabling users to create custom models and simulations. It uses Kotlin for development and Gradle for build automation.  

## 💡 How to Us e  
### Installation Steps  
1. Create a directory for the project:  
   ```bash
   mkdir relativit izat ion-proj ect
   ```
2. Navigate into the dire ctory and clone the repo:  
    ```bash  
    cd relativit ization-proje ct  
    git clone https: //github.com/A driankhl/re lativitizati on.git  
    ```
3. Download and extract game assets:  
     ```bash   
     mkdir relativiti zation-art  
     wget -P relat ivitiz ation-art https: / /file dn.com/l T8KE AGhB 7RXd UYN4y kED5 Y/rel ativitizatio n-asset s/assets.zip  
     7z e x relativiti za tion-art/assets .zip -orel ativit izati on-art/  
     ```
4. Navigate to the project root:  
      ```bash    
      cd relativiti zal ion  
      ```

### Running the Game  
- Desktop Application:  
  ```bash 
  ./gradlew: gdx-desktop :run  
  ```
- Build Fat Jar:  
 ```bash     
 ./grad lew:gdx-desktop:f atJar  
 ```
- Android APK:  
```bash  
./gradle w:gdx-android :assembleSt anda lone  
```

#### Running Simulations  
To run simulations, execute:  
```
./grad le w:simulations:ru n -Pma inCl ass=re lativ itiza tion.gam e.Typica lGameK t -Ppro cessorCoun t=2-Pra mPercentag e=2 5
```  

## ⚙️ Citation  
No cit ation prov ided