[⬅️ Retour à la Liste des Epics](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)

---
## **Description et Vision d'affaires**
Cette épic constitue le socle invisible de l'application Oboeru. L'utilisateur final ne la verra jamais, mais sans elle, aucune fonctionnalité ne peut exister de manière sécurisée et pérenne. Contrairement aux autres Epics, celui-ci ne livre pas de valeur métier directe sur l'interface : il pose l'infrastructure logicielle complète (initialisation des frameworks Next.js et FastAPI), configure les environnements virtuels, et prépare la base de données via la conteneurisation (Docker). Il intègre également la philosophie du "Security by Design" en instaurant dès le premier jour les règles de sécurité strictes (gestion des clés API, règles CORS) et pose les rails de l'intégration continue (CI/CD) pour automatiser le lancement des futurs tests. C'est la fondation robuste sur laquelle tout le reste du TFE viendra s'appuyer.


## **Fonctionnalités principales (Architecturales)**
* **Initialisation de la Stack Technique :** Création des dépôts (repositories), configuration initiale du framework Frontend (Next.js/React) et du framework Backend (FastAPI/Python).
* **Conteneurisation (Docker) :** Mise en place des fichiers `docker-compose` pour isoler et faire tourner la base de données relationnelle (PostgreSQL) de manière identique sur n'importe quelle machine de développement.
* **Sécurité globale et Environnements :** Création des fichiers `.env` pour cacher les secrets (clés API Google/OpenAI, mots de passe DB) et configuration des politiques de requêtes inter-domaines (CORS) pour que le front et le back puissent communiquer sans faille.
* **Intégration Continue (CI/CD) :** Création d'une pipeline automatisée (ex: GitHub Actions) qui se chargera de vérifier que le code compile et que les tests passent à chaque modification.


## **Enjeux Techniques et "Developer Experience" (DX)**
* **Reproductibilité :** Un autre développeur (ou le jury de ton TFE) doit pouvoir cloner le projet, taper une seule commande (comme `docker-compose up`), et voir l'application fonctionner sur son propre ordinateur sans erreurs complexes.
* **Sécurité absolue :** Si une clé API externe (TTS) ou les identifiants de la base de données "fuitent" sur un dépôt public (GitHub), le projet est compromis. La gestion des variables d'environnement est critique ici.
* **Maintenabilité :** Une bonne séparation des dossiers (Architecture propre) entre la logique métier de Python et les composants d'interface de React évitera le code "plat de spaghettis" sur la fin du projet.


## **Objectifs**
* **Mise en place des dossiers :** L'Administrateur dispose d'une structure de projet claire et versionnée sur Git.
* **Lancement des serveurs :** Le serveur front (Next.js) et le serveur back (FastAPI) démarrent et répondent sur leurs ports respectifs (ex: 3000 et 8000).
* **Base de données isolée :** Une instance PostgreSQL tourne proprement dans un conteneur Docker, prête à recevoir des tables.
* **Communication Front-Back :** Le frontend arrive à envoyer une requête test "Hello World" au backend sans être bloqué par les règles CORS du navigateur.
* **Protection des secrets :** Aucune donnée sensible n'est écrite en "dur" dans le code source.


## **Liste des Tâches Techniques (TT)**

* **TT-001 (Initialisation des dépôts) :** En tant qu'**Administrateur**, je veux initialiser les projets Next.js et FastAPI avec Git, afin de versionner mon code et d'avoir ma structure de base.
* **TT-002 (Conteneurisation Base de Données) :** En tant qu'**Administrateur**, je veux configurer un fichier `docker-compose.yml` pour PostgreSQL, afin d'avoir une base de données de développement isolée et facile à lancer.
* **TT-003 (Variables d'environnement) :** En tant qu'**Administrateur**, je veux implémenter la gestion des fichiers `.env` ignorés par Git (`.gitignore`), afin de sécuriser mes futures clés d'API externes et mots de passe.
* **TT-004 (Configuration réseau / CORS) :** En tant qu'**Administrateur**, je veux configurer les politiques CORS sur mon serveur FastAPI, afin que mon interface Next.js soit autorisée à lui envoyer des données.
* **TT-005 (Pipeline d'intégration CI/CD) :** En tant qu'**Administrateur**, je veux créer un fichier de configuration GitHub Actions de base, afin que mes futurs tests unitaires (Pytest/Jest) se lancent automatiquement à chaque *commit*.
* **TT-006 (Architecture Frontend):** En tant qu'**Administrateur/Développeur**, je veux restructurer mon projet Next.js en déplaçant le code dans un dossier `src` et en adoptant une architecture par fonctionnalités (`features`). Chaque fonctionnalité encapsulera sa propre logique métier, son interface et ses états, afin de garantir une séparation stricte des responsabilités et une maintenabilité optimale. 

* **TT-007 (Uniformisation UI/UX):** En tant que Développeur, je veux disposer d'un socle de styles globaux et de composants UI réutilisables (chargement, gestion d'erreurs, boutons, cartes, alertes et en-tête uniformisé), afin qu'un ajustement visuel se propage automatiquement sur toute l'application sans dupliquer le code. 

[⬅️ Retour à la Liste des Epics](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)

---