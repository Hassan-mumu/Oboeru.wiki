# 6. Technologies

- Liste des technologies utilisées
- Intérêt, justification du choix
- Comparaison avec alternatives (tableaux possibles)

Après avoir analysé le cahier des charges, j'ai réalisé que cette étape est cruciale. En effet, les choix technologiques que je vais faire vont directement impacter ma capacité à implémenter les fonctionnalités complexes demandées par ma cliente, notamment tout ce qui touche au traitement audio/vidéo et au parsing de fichiers Excel.

L'application doit d'abord fonctionner sur PC, mais ma cliente envisage à long terme d'avoir des comptes utilisateurs et une application mobile pour écouter les pistes. Après avoir réfléchi aux différentes architectures possibles, **le format d'Application Web (SaaS)** m'apparaît comme le plus judicieux. Il permettra une utilisation immédiate sur PC via un navigateur, centralisera les calculs lourds de génération audio/vidéo sur un serveur, et servira de fondation pour une future application mobile qui se connecterait via une API.

Voici les choix que j'ai retenus après avoir comparé plusieurs options.

## 📱 Frontend

### Framework Principal : React.js (avec Next.js)

#### 🎯 Pourquoi ce choix ?
En me documentant sur les frameworks frontend, j'ai vite compris que pour une application avec des tableaux de bord dynamiques (gestion des fichiers, paramètres de génération, lecteur audio intégré), **React.js** s'impose comme un standard solide. Ce qui m'a particulièrement intéressé, c'est d'utiliser **Next.js** par-dessus React. Ce framework prépare le terrain pour l'avenir : il gère nativement le routage et l'authentification (indispensable pour les futurs comptes utilisateurs). J'ai aussi découvert qu'une application React peut facilement devenir une PWA (Progressive Web App) installable sur PC, voire servir de base à une future app mobile via React Native. C'est un avantage non négligeable pour la suite du projet.

### Styling : Tailwind CSS

#### 🎨 Mon choix de framework CSS
Après avoir testé différentes approches, mon choix s'est porté sur **Tailwind CSS** et son approche utilitaire.

#### 📊 Ce que j'ai comparé

| Outil | Avantages | Limites (selon mon analyse) |
|-------|-----------|-----------------------------|
| **Tailwind CSS (mon choix)** | Je développe très rapidement, les fichiers CSS sont légers en production, je peux faire du design sur mesure sans me soucier de surcharger mon code. | Je dois apprendre pas mal de classes au début, et mon code HTML peut devenir visuellement chargé. |
| **Bootstrap** | Prise en main facile, les composants sont prêts à l'emploi. | Le design est très reconnaissable ("look Bootstrap"), difficile à personnaliser vraiment, et la librairie est lourde. |
| **SASS / Vanilla CSS** | J'ai un contrôle total, pas de dépendances externes. | C'est chronophage à maintenir sur un gros projet, et je risque d'avoir des duplications de code ou des conflits de noms de classes. |

---

## ⚙️ Backend & Traitement de données

### Framework Principal : Python (avec FastAPI)

#### 🎯 Pourquoi ce choix ?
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

#### 📊 Ce que j'ai comparé

| Outil | Avantages | Limites (selon mon analyse) |
|-------|-----------|-----------------------------|
| **Python / FastAPI (mon choix)** | L'écosystème est imbattable pour l'audio/vidéo et les données, c'est très performant (asynchrone), et la documentation est générée automatiquement. | C'est un peu moins optimisé que Node.js pour les flux constants de données en temps réel (WebSockets intenses). |
| **Node.js / Express** | Je pourrais utiliser le même langage (JavaScript/TypeScript) en front et en back. | Les librairies pour manipuler l'audio/vidéo et analyser des données sont beaucoup moins matures et performantes qu'en Python. |
| **Java / Spring Boot** | C'est robuste, sécurisé, et ma cliente formatrice maîtrise Java. | Franchement, c'est trop lourd et complexe pour des scripts de génération média. |

---

## 🧪 Testing

### 1. Tests unitaires — Choix : Pytest (Backend) & Jest (Frontend)

#### 🎯 Pourquoi ces choix ?
Je sais qu'il est vital de tester les fonctions critiques comme le parseur de fichiers Excel ou le calculateur de silences. Après avoir cherché, **Pytest** est clairement le standard en Python avec sa syntaxe claire. Pour le frontend, **Jest** est l'outil le plus performant pour tester les composants React.

**Ce que j'ai envisagé pour le backend**

| Outil | Avantages | Limites (selon mon analyse) |
|-------|-----------|-----------------------------|
| **Pytest (mon choix)** | La syntaxe est simple (juste `assert`), le système de "fixtures" est très puissant pour simuler des fichiers Excel ou audio, et c'est très populaire. | Je devrai peut-être installer des plugins pour certaines fonctionnalités avancées. |
| **Unittest** | C'est intégré nativement dans Python, pas d'installation. | La syntaxe est très verbeuse (inspirée de Java JUnit), moins moderne et lisible que Pytest. |

### 2. Tests d'intégration — Choix : FastAPI TestClient & SuperTest

#### 🎯 Pourquoi ces choix ?
Les tests d'intégration vont me permettre de vérifier que mon frontend communique bien avec mon backend. Par exemple : "Si j'envoie un fichier, est-ce que l'API me renvoie bien un statut 200 et lance la génération ?" Ce qui m'a séduit dans le **TestClient** de FastAPI, c'est qu'il permet de tester les routes API sans même lancer de serveur réel, ce qui rend les tests extrêmement rapides.

**Ce que j'ai envisagé**

| Outil | Avantages | Limites (selon mon analyse) |
|-------|-----------|-----------------------------|
| **FastAPI TestClient (mon choix)** | C'est natif, l'exécution est ultra-rapide, et c'est parfaitement intégré à Pytest. | C'est limité à l'écosystème Python/FastAPI (ne teste pas le réseau réel). |
| **Postman / Newman** | L'interface graphique est visuelle, et je peux automatiser des collections d'appels API facilement. | La configuration est plus lourde pour l'intégrer dans une pipeline CI/CD (GitHub Actions). |

### 3. Tests End-to-End (E2E) — Choix : Playwright

#### 🎯 Pourquoi ce choix ?
Le test E2E va me permettre de simuler le parcours complet d'un utilisateur sur son navigateur. Par exemple : se connecter, uploader un Excel, paramétrer la voix, cliquer sur Générer, et vérifier que le téléchargement démarre. En me documentant, j'ai découvert que **Playwright** (développé par Microsoft) est aujourd'hui l'outil le plus moderne et rapide pour cela.

**Ce que j'ai comparé**

| Outil | Avantages | Limites (selon mon analyse) |
|-------|-----------|-----------------------------|
| **Playwright (mon choix)** | Il supporte tous les navigateurs modernes, il est extrêmement rapide, et il permet d'enregistrer des vidéos des tests qui échouent. | La communauté est un peu plus petite que Cypress (car c'est plus récent). |
| **Cypress** | Très mature, excellente documentation, et l'interface de débogage "Time-travel" est fantastique. | C'est moins performant sur les scénarios multi-onglets, et la configuration peut être capricieuse. |
| **Selenium** | C'est le pionnier historique, ça fonctionne avec pratiquement tous les langages et navigateurs. | C'est lent, la configuration est complexe, et les tests sont souvent "flaky" (ils échouent aléatoirement). |