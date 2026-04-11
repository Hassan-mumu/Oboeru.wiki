# 3. Backlog
## A. Types d'utilisateurs/Personas

###  1. Le Visiteur (Non connecté)
* **Qui est-il ?** Un étudiant ou curieux qui découvre l'application ou qui a un besoin ponctuel.
* **Son but :** Générer rapidement un fichier audio ou vidéo à partir de sa propre liste de vocabulaire pour l'écouter plus tard.
* **Ses accès :** Il peut importer un Excel, configurer ses silences, générer le fichier et le télécharger sur son PC. 
* **Ses limites :** Une fois la page fermée, son fichier est perdu (pas de sauvegarde). Il n'a pas accès à la révision interactive ni aux statistiques.

### 2. L'Apprenant (Utilisateur Inscrit)
* **Qui est-il ?** L'utilisateur principal, engagé dans un processus d'apprentissage sur le long terme.
* **Son but :** Optimiser sa mémorisation et centraliser tous ses supports de révision au même endroit.
* **Ses accès :** Il possède toutes les capacités du Visiteur, **plus** la sauvegarde de ses générations dans sa bibliothèque ("Mes Médias"), l'accès au lecteur de révision interactive (Active Recall), et le suivi de sa progression via le tableau de bord des statistiques.

### 3. L'Administrateur (Gestionnaire de la plateforme)
* **Qui est-il ?** moi, en tant que créateur et mainteneur du projet.
* **Son but :** Garantir que le SaaS tourne correctement.
* **Ses accès :** Gérer les comptes utilisateurs (suppressions, support), surveiller la consommation des API (Text-to-Speech) pour contrôler les coûts, et assurer la maintenance technique.


## B. Liste des Epics

### [Epic 0 : Architecture globale](https://github.com/Hassan-mumu/Oboeru/wiki/EPIC-:-Architecture-globale)

C'est le socle invisible. L'utilisateur ne le verra jamais, mais sans lui, rien ne fonctionne. Contrairement aux autres Epics, celui-là ne livre aucune fonctionnalité directe : il pose juste l'infrastructure de base (initialisation de Next.js et FastAPI, environnements virtuels, Docker pour la base de données), les règles de sécurité (gestion des clés API, CORS), et une pipeline CI/CD pour automatiser les tests. C'est la fondation sur laquelle tout le reste viendra s'appuyer.

### [Epic 1 : Gestion des Utilisateurs et Sécurité](https://github.com/Hassan-mumu/Oboeru/wiki/EPIC-:-Gestion-des-Utilisateurs)

Regroupe tout ce qui touche à l'identité de l'utilisateur et à la protection de ses données. Concrètement, ça inclut la création de compte, la connexion (classique ou via Google), et la page de profil. C'est aussi dans cet Epic que je vais gérer la sauvegarde des préférences globales – par exemple, quel type de voix l'utilisateur préfère ou à quelle vitesse il veut écouter par défaut. L'idée, c'est qu'il n'ait pas à tout reconfigurer à chaque fois qu'il revient.

### [Epic 2 : Ingestion et Préparation des Données](https://github.com/Hassan-mumu/Oboeru/wiki/EPIC-2-:-Ingestion-et-Pr%C3%A9paration-des-Donn%C3%A9e)

C'est la toute première étape du parcours utilisateur : récupérer la matière brute et la rendre compréhensible par l'application. L'utilisateur doit pouvoir fournir ses données sous forme de texte, typiquement via un fichier Excel. Dans cet Epic, je vais donc m'occuper du système de "Drag & Drop" (glisser-déposer), de la lecture du fichier Excel par le backend avec Pandas, de l'identification des colonnes (langue source, traduction...), et enfin de l'affichage d'un tableau de prévisualisation. Comme ça, l'utilisateur peut vérifier lui-même que tout a bien été interprété avant de continuer.

### [Epic 3 : Moteur de Génération Audio & Vidéo](https://github.com/Hassan-mumu/Oboeru/wiki/EPIC-3-:-Moteur-de-G%C3%A9n%C3%A9ration-Audio-et-Vid%C3%A9o)

Le cœur du projet. Cet Epic rassemble tout ce qui touche à la création technique des supports d'apprentissage : les appels aux API de synthèse vocale (Text-to-Speech), l'assemblage des différentes pistes audio, et l'ajout de paramètres importants comme l'insertion de silences réglables entre la phrase en français et celle en japonais. Je vais aussi m'occuper ici de l'édition des Tags MP3, histoire que tout s'affiche correctement sur l'écran d'une autoradio, et potentiellement de la génération de la version vidéo avec les phrases qui s'affichent à l'écran au bon moment.

### [Epic 4 : Espace d'Apprentissage Interactif](https://github.com/Hassan-mumu/Oboeru/wiki/EPIC-4-:-Espace-d'Apprentissage-Interactif)

C'est l'Epic qui correspond à ma page de "Mode Révision Active". Elle regroupe toutes les fonctionnalités qui permettent à l'étudiant d'interagir avec ses médias : le lecteur vidéo (simulé), le chronomètre pour le mode oral, la zone de saisie pour le mode écrit, et surtout la logique d'auto-évaluation avec les boutons "Vrai/Faux". Ces boutons sont essentiels, car ils vont me permettre de savoir si l'utilisateur a bien mémorisé chaque mot ou non.

### [Epic 5 : Suivi des Performances et Statistiques](https://github.com/Hassan-mumu/Oboeru/wiki/EPIC-5-:--Suivi-des-Performances-et-Statistiques)

Celui-ci donne du sens à toutes les données que je vais collecter. L'objectif est d'analyser la mémorisation de l'utilisateur pour lui fournir des statistiques utiles. Je vais donc calculer son taux de rétention, créer des graphiques de progression (de la dataviz), et faire la différence entre le temps qu'il passe en écoute active (devant son écran) et en écoute passive (les fichiers audio générés pour la voiture ou le sommeil). C'est aussi dans cet Epic que je vais gérer la bibliothèque "Mes Médias", pour que l'utilisateur puisse trier et retrouver facilement ses leçons.

### [Epic 6 : Fonctionnalités Avancées et Expérimentales](https://github.com/Hassan-mumu/Oboeru/wiki/Epic-6-:-Fonctionnalit%C3%A9s-Avanc%C3%A9es-et-Exp%C3%A9rimentales)

J'ai prévu celui-ci pour les fonctionnalités "bonus" ou futures. Montrant que j'ai pensé à l'évolution du projet, sans que ce soit indispensable pour la version de base. Ici, je vais rassembler tout ce qui touche à la "réactivation ciblée de la mémoire" (TMR) avec l'ajout de sons neutres pour la nuit, l'analyse du sommeil via un dispositif externe, ou encore l'importation de sources alternatives comme des paquets Anki ou la reconnaissance d'images (OCR) sur des livres scannés.

## C. User Stories (ordonnées par priorité)

### Modèle de User Story (US)

#### Informations générales
- **Code unique :** US-XXX  
- **Titre :** [Titre clair et complet]  
- **Epic associé :** [Nom de l’Epic]  
- **Valeur pour le client :** [Estimation de la valeur business]  

#### Description
[Description claire et complète de la User Story]  

#### Critères d’acceptation (Définition of Done) idéalement sous forme de scénarios

#### Préparation avant Sprint Planning
#### Analyse technique
- [Liste et analyse de ce qui est nécessaire pour bien réaliser la US]  

#### Décomposition en sous-tâches

#### Pendant Sprint Planning
- **Estimation de la complexité :** [Nombre de points ou heures]  