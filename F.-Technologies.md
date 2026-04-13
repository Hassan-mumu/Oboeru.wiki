# 6. Technologies

Après avoir analysé le cahier des charges, j'ai réalisé que cette étape est cruciale. En effet, les choix technologiques que je vais faire vont directement impacter ma capacité à implémenter les fonctionnalités complexes demandées par ma cliente, notamment tout ce qui touche au traitement audio/vidéo et au parsing de fichiers Excel.

L'application doit d'abord fonctionner sur PC, mais j'envisage à long terme d'avoir des comptes utilisateurs et une application mobile pour écouter les pistes. Après avoir réfléchi aux différentes architectures possibles, **le format d'Application Web (SaaS)** m'apparaît comme le plus judicieux. Il permettra une utilisation immédiate sur PC via un navigateur, centralisera les calculs lourds de génération audio/vidéo sur un serveur, et servira de fondation pour une future application mobile qui se connecterait via une API.

Voici les choix que j'ai retenus après avoir comparé plusieurs options.

##  Frontend

### Framework Principal : React.js (avec Next.js)

####  Pourquoi ce choix ?
En me documentant sur les frameworks frontend, j'ai vite compris que pour une application avec des tableaux de bord dynamiques (gestion des fichiers, paramètres de génération, lecteur audio intégré), **React.js** s'impose comme un standard solide. Ce qui m'a particulièrement intéressé, c'est d'utiliser **Next.js** par-dessus React. Ce framework prépare le terrain pour l'avenir : il gère nativement le routage et l'authentification (indispensable pour les futurs comptes utilisateurs). J'ai aussi découvert qu'une application React peut facilement devenir une PWA (Progressive Web App) installable sur PC, voire servir de base à une future app mobile via React Native. C'est un avantage non négligeable pour la suite du projet.

### Styling : Tailwind CSS

####  Mon choix de framework CSS
Après avoir testé différentes approches, mon choix s'est porté sur **Tailwind CSS** et son approche utilitaire.

####  Ce que j'ai comparé

| Outil | Avantages | Limites (selon mon analyse) |
|-------|-----------|-----------------------------|
| **Tailwind CSS (mon choix)** | Je développe très rapidement, les fichiers CSS sont légers en production, je peux faire du design sur mesure sans me soucier de surcharger mon code. | Je dois apprendre pas mal de classes au début, et mon code HTML peut devenir visuellement chargé. |
| **Bootstrap** | Prise en main facile, les composants sont prêts à l'emploi. | Le design est très reconnaissable ("look Bootstrap"), difficile à personnaliser vraiment, et la librairie est lourde. |
| **SASS / Vanilla CSS** | J'ai un contrôle total, pas de dépendances externes. | C'est chronophage à maintenir sur un gros projet, et je risque d'avoir des duplications de code ou des conflits de noms de classes. |

---

##  Backend & Traitement de données

### Framework Principal : Python (avec FastAPI)

####  Pourquoi ce choix ?
C'est la décision la plus importante de mon TFE. En listant toutes les tâches techniques demandées, je me suis rendu compte que l'application doit :
- lire des fichiers Excel
- appeler des API de Text-to-Speech (TTS)
- manipuler de l'audio (comme dans Audacity)
- modifier des tags MP3
- générer de la vidéo synchronisée

Après avoir exploré les options, **Python s'impose comme le candidat idéal**. Voici comment je compte l'utiliser :
- **Pour les données :** la librairie `pandas` gérera parfaitement les fichiers Excel.
- **Pour les médias :** `FFmpeg-python` et `Pydub` me permettront de faire le montage audio/vidéo et l'ajout de silences automatisés.
- **Pour l'API :** **FastAPI** est moderne, rapide, et parfait pour créer l'interface entre mon frontend React et mes scripts Python.

####  Ce que j'ai comparé

| Outil | Avantages | Limites (selon mon analyse) |
|-------|-----------|-----------------------------|
| **Python / FastAPI (mon choix)** | L'écosystème est imbattable pour l'audio/vidéo et les données, c'est très performant (asynchrone), et la documentation est générée automatiquement. | C'est un peu moins optimisé que Node.js pour les flux constants de données en temps réel (WebSockets intenses). |
| **Node.js / Express** | Je pourrais utiliser le même langage (JavaScript/TypeScript) en front et en back. | Les librairies pour manipuler l'audio/vidéo et analyser des données sont beaucoup moins matures et performantes qu'en Python. |
| **Java / Spring Boot** | C'est robuste, sécurisé, et ma cliente formatrice maîtrise Java. | Franchement, c'est trop lourd et complexe pour des scripts de génération média. |

---

##  Base de données (Stockage & Statistiques)

### Système de Gestion de Base de Données (SGBD) : PostgreSQL

####  Pourquoi ce choix ?
En réfléchissant à la structure des données que va manipuler Oboeru, j'ai réalisé qu'elles sont très structurées et interconnectées : des utilisateurs possèdent des projets (médias), qui contiennent eux-mêmes des listes de vocabulaire, lesquelles génèrent des statistiques d'apprentissage quotidiennes (le fameux suivi du "Rappel Actif" et des temps d'écoute). Pour garantir l'intégrité de tous ces liens et pouvoir faire des requêtes statistiques complexes (comme générer les graphiques du tableau de bord), une base de données relationnelle (SQL) est indispensable.

Après m'être documenté, **PostgreSQL** m'apparaît comme le meilleur choix. C'est aujourd'hui le SGBD open-source le plus puissant, fiable et performant pour ce type de structure. De plus, il s'intègre parfaitement avec des ORM Python modernes comme SQLAlchemy ou SQLModel, ce qui facilitera grandement la liaison avec mon API FastAPI.

#### Ce que j'ai comparé

| Outil | Avantages | Limites (selon mon analyse) |
|-------|-----------|-----------------------------|
| **PostgreSQL (mon choix)** | Fiabilité absolue pour les données relationnelles (utilisateurs, leçons, stats). Excellente gestion des requêtes complexes nécessaires pour les graphiques du tableau de bord. | Je dois concevoir un schéma strict dès le départ (prévoir des migrations si la structure évolue). |
| **MongoDB (NoSQL)** | Très flexible, parfait si la structure des données change constamment. Le format JSON natif est très proche du JavaScript. | Les données éducatives sont fondamentalement relationnelles. Gérer les liaisons complexes (relier une erreur à un mot, lui-même lié à un utilisateur) deviendrait vite chaotique en NoSQL. |
| **Firebase (BaaS)** | Configuration quasi immédiate, gère l'authentification et l'hébergement en plus de la base. | Je deviendrais dépendant de l'écosystème Google (Vendor lock-in). Les requêtes statistiques complexes sont coûteuses et difficiles à réaliser. |

---

##  API Externes & Services Tiers

### Génération Vocale (Text-to-Speech) : Google Cloud TTS & OpenAI API

####  Pourquoi ce choix ?
L'un des objectifs fondamentaux du projet est d'automatiser la génération de la voix, qui est actuellement réalisée manuellement en récupérant les audios de Google Translate. Pour obtenir un résultat professionnel qui donne envie à l'utilisateur d'écouter les pistes générées (que ce soit en voiture ou pour réviser), la qualité de la synthèse vocale est primordiale.

Mon choix s'oriente vers une combinaison (ou un choix final à affiner) entre **Google Cloud TTS** et **OpenAI TTS**. Ce que j'ai compris en me renseignant : Google Cloud permet un contrôle très fin via le SSML (Speech Synthesis Markup Language) pour intégrer des pauses ou ajuster la prononciation du japonais, tandis qu'OpenAI offre un rendu vocal d'un naturel bluffant. La bonne nouvelle, c'est que les deux s'intègrent très facilement en Python, je pourrai donc les tester toutes les deux.

####  Ce que j'ai comparé

| Outil | Avantages | Limites (selon mon analyse) |
|-------|-----------|-----------------------------|
| **Google Cloud TTS (mon choix #1)** | Supporte une quantité massive de langues (dont le japonais avec différents accents). Permet d'utiliser le SSML pour contrôler précisément les silences, le rythme et l'intonation. | Les voix "Standard" font parfois un peu robotiques. Je devrai impérativement utiliser les voix "Neural2" (légèrement plus coûteuses) pour un bon résultat. |
| **OpenAI TTS (mon choix #2)** | La qualité et le naturel des voix sont actuellement parmi les meilleurs du marché. Le rendu est extrêmement fluide et humain. | Offre moins de langues et de paramètres de customisation fine (pas de SSML natif pour insérer des silences de 3.5 secondes exactes, par exemple). |
| **ElevenLabs** | C'est le nec plus ultra de la synthèse vocale, avec possibilité de cloner des voix ou de générer des émotions spécifiques. | Le coût de l'API est beaucoup trop élevé pour une application qui va générer de longs fichiers audios à partir de tableaux Excel. |

---

##  Testing

### 1. Tests unitaires — Choix : Pytest (Backend) & Jest (Frontend)

####  Pourquoi ces choix ?
Je sais qu'il est vital de tester les fonctions critiques comme le parseur de fichiers Excel ou le calculateur de silences. Après avoir cherché, **Pytest** est clairement le standard en Python avec sa syntaxe claire. Pour le frontend, **Jest** est l'outil le plus performant pour tester les composants React.

**Ce que j'ai envisagé pour le backend**

| Outil | Avantages | Limites (selon mon analyse) |
|-------|-----------|-----------------------------|
| **Pytest (mon choix)** | La syntaxe est simple (juste `assert`), le système de "fixtures" est très puissant pour simuler des fichiers Excel ou audio, et c'est très populaire. | Je devrai peut-être installer des plugins pour certaines fonctionnalités avancées. |
| **Unittest** | C'est intégré nativement dans Python, pas d'installation. | La syntaxe est très verbeuse (inspirée de Java JUnit), moins moderne et lisible que Pytest. |

### 2. Tests d'intégration — Choix : FastAPI TestClient & SuperTest

####  Pourquoi ces choix ?
Les tests d'intégration vont me permettre de vérifier que mon frontend communique bien avec mon backend. Par exemple : "Si j'envoie un fichier, est-ce que l'API me renvoie bien un statut 200 et lance la génération ?" Ce qui m'a séduit dans le **TestClient** de FastAPI, c'est qu'il permet de tester les routes API sans même lancer de serveur réel, ce qui rend les tests extrêmement rapides.

**Ce que j'ai envisagé**

| Outil | Avantages | Limites (selon mon analyse) |
|-------|-----------|-----------------------------|
| **FastAPI TestClient (mon choix)** | C'est natif, l'exécution est ultra-rapide, et c'est parfaitement intégré à Pytest. | C'est limité à l'écosystème Python/FastAPI (ne teste pas le réseau réel). |
| **Postman / Newman** | L'interface graphique est visuelle, et je peux automatiser des collections d'appels API facilement. | La configuration est plus lourde pour l'intégrer dans une pipeline CI/CD (GitHub Actions). |

### 3. Tests End-to-End (E2E) — Choix : Playwright

####  Pourquoi ce choix ?
Le test E2E va me permettre de simuler le parcours complet d'un utilisateur sur son navigateur. Par exemple : se connecter, uploader un Excel, paramétrer la voix, cliquer sur Générer, et vérifier que le téléchargement démarre. En me documentant, j'ai découvert que **Playwright** (développé par Microsoft) est aujourd'hui l'outil le plus moderne et rapide pour cela.

**Ce que j'ai comparé**

| Outil | Avantages | Limites (selon mon analyse) |
|-------|-----------|-----------------------------|
| **Playwright (mon choix)** | Il supporte tous les navigateurs modernes, il est extrêmement rapide, et il permet d'enregistrer des vidéos des tests qui échouent. | La communauté est un peu plus petite que Cypress (car c'est plus récent). |
| **Cypress** | Très mature, excellente documentation, et l'interface de débogage "Time-travel" est fantastique. | C'est moins performant sur les scénarios multi-onglets, et la configuration peut être capricieuse. |
| **Selenium** | C'est le pionnier historique, ça fonctionne avec pratiquement tous les langages et navigateurs. | C'est lent, la configuration est complexe, et les tests sont souvent "flaky" (ils échouent aléatoirement). |


## Analyse Comparative des Moteurs de Synthèse Vocale (TTS)

Dans le cadre du développement du module de génération audio pour le projet Oboeru, deux solutions majeures du marché ont été évaluées : l'API Text-to-Speech d'OpenAI et Google Cloud Text-to-Speech. L'objectif était d'identifier le moteur offrant le meilleur compromis entre la qualité de restitution, la facilité d'intégration et le coût, tout en répondant aux contraintes académiques du projet et aux besoins spécifiques d'écoute passive de la cliente.

### **1. Qualité vocale et réalisme**
OpenAI propose des modèles vocaux (notamment via son modèle `tts-1`) qui se distinguent par un niveau de naturel et d'intonation extrêmement proche de la voix humaine. Google Cloud TTS offre une restitution de grande qualité avec un large panel de langues, mais conserve parfois une intonation légèrement synthétique sur des phrases longues. Pour une utilisation prolongée en véhicule, le réalisme d'OpenAI constitue un avantage ergonomique et d'apprentissage majeur.

### **2. Facilité d'intégration et architecture**
L'intégration de l'API OpenAI est minimaliste, nécessitant uniquement une clé d'authentification standard sécurisée via les variables d'environnement. À l'inverse, l'écosystème Google Cloud impose la configuration d'un projet sur sa plateforme, la gestion complexe des rôles IAM (Identity and Access Management) et l'utilisation d'un fichier de crédences au format JSON, ce qui alourdit l'architecture initiale du backend.

### **3. Fonctionnalités avancées et gestion des silences**
Google Cloud TTS prend en charge nativement le format SSML (Speech Synthesis Markup Language), permettant d'insérer des balises de pause temporelle directement dans le texte généré. OpenAI ne supporte pas le SSML, ce qui oblige à gérer les silences de manière logicielle en post-traitement.

### **4. Modèle économique**
Google Cloud propose un quota mensuel gratuit très généreux, garantissant l'absence de coûts pour une utilisation modérée. OpenAI fonctionne exclusivement sur un modèle de facturation à l'usage. Cependant, le coût d'OpenAI restant marginal (de l'ordre de 0,015 USD pour 1000 caractères), il est financièrement viable pour une phase de prototypage.

### **Justification du choix technique**
La solution OpenAI a été retenue pour le développement du Proof of Concept (PoC). Ce choix privilégie la qualité d'écoute et la rapidité de déploiement. De plus, l'absence de support SSML chez OpenAI impose le développement d'un module de post-traitement audio sur mesure en Python (manipulation de flux binaires via Pydub) pour générer les silences paramétrables. Cette contrainte technique est stratégique, car elle permet de valider de manière approfondie le pilier "Traitement du signal", exigé par les critères d'évaluation académiques du travail de fin d'études.