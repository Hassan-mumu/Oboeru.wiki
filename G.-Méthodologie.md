# 7. Méthodologie

## A. Bonnes pratiques, outils de communication, sécurité

La gestion de ce projet s'articule autour d'une méthodologie Agile adaptée pour un développeur unique interagissant avec une cliente "métier" (Madame Marie-Noël Vroman). 

* **Sécurité et Gestion des secrets :** Une règle absolue du projet est la séparation stricte entre le code source et les identifiants sensibles. Toutes les clés d'API (OpenAI) et mots de passe de base de données sont isolés dans des fichiers `.env` bloqués par `.gitignore`, garantissant qu'aucune donnée critique ne soit exposée sur les dépôts distants.
* **Documentation continue :** L'API backend est documentée automatiquement et testée en continu grâce à Swagger UI (intégré nativement via FastAPI), permettant une validation rapide des flux de données sans dépendre du frontend.
* **Outils de gestion :** L'ensemble du Backlog (Épics, User Stories, Tâches Techniques) est centralisé et suivi numériquement dans GitHub Projects, garantissant une traçabilité entre chaque ligne de code et le besoin métier.

## B. Organisation du code et linter

### **Architecture du projet :**
Le projet adopte une architecture logicielle moderne de type **Monorepo**, divisée en deux environnements distincts mais co-localisés :
* **Backend (Python / FastAPI) :** Moteur de l'application gérant la logique métier, le parsing de données (Pandas) et le traitement du signal audio (Pydub, API TTS).
* **Frontend (React / Next.js) :** Interface utilisateur interactive et réactive.

### **Stratégie d'implémentation (Roadmap en 6 phases) :**

Afin de minimiser les risques techniques et d'assurer un livrable fonctionnel à chaque étape clé (approche "Produit Minimum Viable"), le développement suit cet ordre chronologique strict :

* **Phase 1 : Le Socle et le PoC (L'indispensable)**
    L'objectif est de valider le cœur technologique (Backend) sans interface visuelle.
    * *TT-001, TT-003 :* Initialisation et variables d'environnement.
    * *US-202 :* Lecture/extraction de fichiers Excel.
    * *US-301 à US-304 :* API Text-to-Speech, gestion des silences, assemblage MP3 et tags.
* **Phase 2 : Le Produit Minimum Viable (L'interface Visiteur)**
    Connexion du moteur au Frontend pour obtenir une application web utilisable.
    * *TT-004 :* Configuration réseau (CORS).
    * *US-201 à US-205 :* Interface d'importation, mapping des colonnes et UX/UI (chargement).
    * **Nouveau  US-206 : Aperçu audio lors de la configuration (Validation d'une ligne avant de tout générer).**
* **Phase 3 : L'Écosystème SaaS (Les Comptes & La Bibliothèque)**
    Transformation du script en véritable plateforme personnalisée.
    * *TT-002 :* Conteneurisation de la DB (Docker).
    * *US-101 à US-107 :* Authentification complète et gestion de profil.
    * **Modification  US-501, US-502, US-507 : Sauvegarde de la collection de phrases en base de données avec le système de TAGS demandé par la cliente.**
* **Phase 4 : L'Apprentissage (Active Recall)**
    Implémentation de la logique pédagogique, sommet fonctionnel du TFE.
    * *US-401 à US-405 :* Lecteur interactif, chronomètre, auto-évaluation Vrai/Faux et sauvegarde des scores.
    * **Nouveau  Refactoring des silences : Le lecteur gère le temps de pause dynamiquement.**
    * **Nouveau  US-406 : Mode Aléatoire (Shuffle) pour mélanger les lignes.**
    * **Nouveau  US-407 : Inversion du sens de révision (Jap -> Fr ou Fr -> Jap).**
* **Phase 5 : La Data-viz et les Statistiques**
    Exploitation des données de révision pour le suivi de la rétention.
    * *US-503 à US-506 :* Tableaux de bord, graphiques, analyse Actif/Passif.
    * **Nouveau  US-508 : Compteur d'écoutes par leçon.**
    * **Nouveau  US-701 : Dashboard Administrateur global pour observer les tendances de l'application.**
* **Phase 6 : Le "Polish", R&D et Bonus**
    Finalisation, automatisation et fonctionnalités expérimentales.
    * *TT-005 :* Pipeline CI/CD.
    * *US-103, US-108... :* SSO Google, abonnements.
    * *US-305, US-601+ :* Génération vidéo MP4 et R&D (OCR, Anki).
    * *TT-005:* Documentation sur le SSR

### Linter et formatage
Pour garantir un code propre, lisible et conforme aux standards de l'industrie, des outils d'analyse statique (Linters) sont imposés sur les deux environnements :
* **Côté Frontend (TypeScript/React) :** Utilisation d'**ESLint** (règles de base Next.js) couplé à **Prettier** pour l'homogénéisation du formatage (espacements, points-virgules).
* **Côté Backend (Python) :** Utilisation stricte des *Type Hints* de Python, avec un formatage respectant les conventions PEP 8.

## Impact sur l'Équipe
Bien que ce projet soit réalisé en solo dans le cadre d'un TFE, la méthodologie appliquée simule un environnement d'équipe professionnelle. La rigueur apportée à la documentation, au nommage des variables et à la séparation des branches Git garantit que le projet pourrait être repris ou audité par n'importe quel autre développeur ou membre du jury sans nécessiter de transfert de connaissances complexe.

## C. Utilisation de Git
Le versioning du projet repose sur la stratégie **GitFlow** (ou GitHub Flow étendu), interdisant toute modification directe sur la branche principale de production.

* **Branches principales :**
    * `main` : Reflète exclusivement le code stable, testé et prêt pour la production.
    * `dev` : Branche d'intégration où sont fusionnées les fonctionnalités terminées.
* **Branches de fonctionnalités (Feature Branches) :** Chaque US ou TT fait l'objet d'une branche dédiée, nommée selon la tâche (ex: `feature/US-202-data-parsing`).
* **Convention de nommage des Commits :** Utilisation des *Conventional Commits* pour une traçabilité parfaite (ex: `feat:` pour une nouvelle fonctionnalité, `fix:` pour une correction, `chore:` pour de la configuration pure).

## D. Organisation des échanges et rythme des réunions
Afin de s'assurer que le produit correspond parfaitement au besoin métier, des cycles d'échanges réguliers sont planifiés :
* **Avec le client métier (Mme Vroman) :** Des points de validation (Démos) sont organisés à la fin des phases critiques (notamment la Phase 1 et Phase 2) pour faire tester l'algorithme d'audio et l'interface, afin d'ajuster rapidement le produit aux retours utilisateurs.
* **Avec le rapporteur académique :** Suivi itératif par e-mail ou réunion pour s'assurer de l'adéquation continue entre l'évolution technique du projet et les exigences académiques du TFE.