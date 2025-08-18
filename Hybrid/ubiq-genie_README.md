<!-- Original Repository Metadata
Repository: ubiq-genie
URL: https://github.com/UCL-VR/ubiq-genie
Stars: 21
Language: TypeScript
Description: Ubiq-Genie is an open-source framework for integrating generative AI capabilities into social VR platforms. It offers a modular approach for server-assisted VR applications, enabling new types of collaborative VR experiences such as conversational agents driven by large language models and voice-driven diffusion-based texture generation.
Primary Category: Hybrid
All Categories: Hybrid
Summarized on: 2025-08-01 13:55:20
-->

# Welcome إلى Ubiق-Genié (0⭐)

## 🌐 Repository Link  
https:// github.com/U CL-VR / ubiq-gen ie

## ✅ Category  
**Primary Catégorie: Hybrid**  
- Approches hybrides combinant plusieurs méthodologies ou technologies  
- **Évidence**: Mots-clés trouvés : mixed  

## 📘 Description  
Ubiق-Genie est un cadre qui permet de construire des applications de réalité mixte collaboratives assistées par serveur avec Unity en utilisant le framework [Ubig](https: // ubiq.on line). Il est particulièrement utile pour créer des applications multijoueurs nécessitant un traitement côté serveur tel que les modèles génératifs, les agents conversationnels et la transcription en temps réel. Le projet inclut des illustrations de deux démos disponibles dans Ubi q-Gen ie.

## 🧾 Paper Source  
[Paper link](https:/ / ub iq.on line / publication / ubi q-gen ie /)  
- Ubi Q-Gen i e paper published on the Ubig website  

## 🔍 Méthode / Approche  
Ubig-Geni e utilise une architecture serveur-client, où le serveur gère les traitements complexes tels que la génération de textures, l'agent conversationnel et la reconnaissance vocale. L'approche combine Unity pour la création d'applications de réalité virtuelle et des outils de traitement côté server via Node.js et Python. Les services sont définis dans le dossier `Node / services`, tandis que les exemples sont fournis dans `Node apps`.

## 🛠️ Comment Utiliser  
### Serveur (Node.j s)
1. Installez [Node.j S](https :// node js.org/en / download /) (v 2 0 ou plus tard) et [Python ](https : // www.python.org / downloads / ) (v. 3. 10 ou supérieur).
2. Clonez ce dépôt quelque part sur votre machine.
3. Ouvrez un terminal dans le répertoire `Node `et exécutez `npm instal l` pour installer les dépendances.
4. Instalez les déPENDANCES Python en naviguant vers le dossier `/Node /services` et exécution `pip instal l - r requir ements .txt`. Assurez-vous d'avoir les bonnes versions de PyT orch et CUDA installées.

### Client(U nity)
1.Installez Unity  6 .0 LTS ([version actuellement utilisée](https:/// unity3d .com / get-unity / download)).
2.Clonez le dépôt sur votre ordinateur local.
3.Ajoutez le dossier Unity à Unity Hub et ouvrez le projet.
4.Naviguez dans le gestionnaire de packages, cliquez sur le package UbiQ (com. ucl. ubiq), allez dans l'onglet "Samples", puis importez l'exemple "Demo(XRI)". Cela ajoutera le package Unity XR Interact ion Toolkit ainsi que certains scripts utilisés par les applications d'exemples Ubi_q-Gen_i_e.

## ⭕ Citation  
Aucune citation fournie.