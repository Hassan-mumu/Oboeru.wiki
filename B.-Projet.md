# 2. Projet
## A. Description textuelle complète

Le projet consiste à développer une application automatisée destinée à la création de supports d'apprentissage audio et vidéo personnalisés. L'outil prendra en entrée des données textuelles brutes (par exemple, un fichier Excel contenant du vocabulaire, de la grammaire, ou des phrases multilingues) et se chargera de générer des fichiers médias prêts à être consommés.

L'application est conçue pour optimiser le temps des utilisateurs en proposant des formats adaptés à des situations spécifiques : l'écoute en voiture pendant les trajets et l'écoute nocturne pendant le sommeil. Elle ciblera initialement l'apprentissage des langues (japonais, anglais, français), mais devra être conçue de manière modulaire pour s'adapter à d'autres matières comme la géographie ou l'anatomie. Le système automatisera un processus actuellement fastidieux qui implique des copier-coller manuels, l'utilisation de Google Traduction pour la synthèse vocale (TTS), et le montage de pistes sur Audacity.

## B. Maquettes ou schémas

### 1. Introduction et Objectifs

L'interface de l'application Oboeru a été conçue pour répondre à un objectif clair : fournir une application permettant de créer des supports audio et/ou vidéo destinés à l'apprentissage de nouvelles matières. Le défi principal de la conception (UI/UX) était de rendre un processus technique (la conversion de données Excel en pistes audio paramétrables) accessible et intuitif pour tout type d'étudiant.

Le design a été pensé pour minimiser la charge cognitive de l'utilisateur, en séparant clairement la phase de création technique de la phase de révision active.
### 2. Identité Visuelle et Choix Graphiques

L'interface repose sur un design épuré, utilisant la méthode du "Dashboard" (Tableau de bord) avec un système de cartes sur un fond clair.

- Le Vert Forêt : Utilisé comme couleur principale (Header, boutons d'action primaire). Il évoque la concentration, la validation et l'aspect studieux (C'est juste ma couleur préféré..).

- Le Rose Sakura : Utilisé par touches subtiles (logo, icônes, alertes douces). Il fait écho au thème principal du projet axé sur l'apprentissage du japonais(ça allait bien avec le vert).

- Typographie et Espacement : Les textes "respirent" grâce à des marges généreuses, évitant l'effet de surcharge souvent présent dans les applications éducatives.

### 3. Parcours Utilisateur (User Flow)

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/da6ae0ab-e4f4-4344-a418-26ecea1e4dcb" /><img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/7c77e4c6-421a-4f95-bb1e-f4451b45d4eb" />

### A. Onboarding et Authentification
Les pages de connexion et d'inscription vont à l'essentiel. L'intégration de la connexion via Google (SSO) a été choisie pour réduire la friction à l'entrée et permettre à l'utilisateur d'accéder immédiatement à son espace de travail.

#### B. Importation des Données (Nouveau Projet)

<img width="3730" height="auto" alt="image" src="https://github.com/user-attachments/assets/cc0302ae-5d2c-401d-9397-10223a0f635b" />

L'écran d'accueil invite immédiatement à l'action. L'application reçoit les données sous format texte (par exemple sous format d'un fichier Excel) et génère un audio ou une vidéo. La zone centrale de glisser-déposer (Drag & Drop) centralise cette action. L'ajout d'options secondaires (Anki, Scanner OCR) montre l'évolutivité de l'outil.

#### C. Configuration du Fichier

<img width="3730" height="auto" alt="image" src="https://github.com/user-attachments/assets/23a4e459-158e-4103-bf7d-714f93ec3149" />


Cette page est le pont entre la donnée brute et le média généré. Les choix UI ont été faits pour rassurer l'utilisateur :

- Un tableau de prévisualisation permet de vérifier que les données ont été correctement extraites.

- Les contrôles audios répondent au besoin précis de proposer des paramètres comme l'ajout de silences (et préciser leurs durées).

#### D. Apprentissage et Révision Active

<img width="3730" height="auto" alt="image" src="https://github.com/user-attachments/assets/d9e23153-1c56-401d-898c-919b4b64ee98" />

- Un chronomètre visuel (anneau) impose un rythme de réflexion.

<img width="3730" height="auto" alt="image" src="https://github.com/user-attachments/assets/0642d6f7-93c6-42ac-b967-36db7dcfc100" />

- L'auto-évaluation (boutons "Vrai" / "Faux") permet de stimuler le Rappel Actif (Active Recall) et de générer la donnée nécessaire au suivi.


C'est le cœur interactif de l'application. Pour faciliter l'adoption, l'interface imite un lecteur vidéo classique (barre de progression en bas, contrôles de lecture, réglage du volume). Un bouton de téléchargement est prévu pour l'écoute nomade.

#### E. Gestion de la Bibliothèque (Mes Médias)

<img width="3730" height="auto" alt="image" src="https://github.com/user-attachments/assets/76f4dd70-09bd-4ab8-86b5-3cfca8c9461f" />


L'affichage en grille avec des cartes permet de différencier rapidement les formats générés (Audio vs Vidéo) grâce à un système d'icônes. L'utilisateur garde le contrôle total sur ses créations (Modifier, Supprimer, Réviser).

#### F. Suivi des Performances (Statistiques)

<img width="3730" height="auto" alt="image" src="https://github.com/user-attachments/assets/a7877f80-bbc3-47ac-8f5d-fba59b9f2e89" />


La page de statistiques utilise la visualisation de données (Data-viz) pour rendre les résultats lisibles au premier coup d'œil.

- Elle distingue l'effort actif (face à l'écran) de l'effort passif, justifiant l'idée que certains fichiers audios seraient utilisés pour apprendre en conduisant, d'autres en dormant.

- Une liste intelligente propose des "Projets à consolider" en se basant sur le taux de rétention, guidant l'étudiant vers ses points faibles.

#### G. Profil et Paramètres Globaux

<img width="3730" height="auto" alt="image" src="https://github.com/user-attachments/assets/71163372-176f-4afb-8acc-67193653e00f" />


L'espace utilisateur centralise les préférences par défaut (Type de voix, vitesse de lecture). Cela évite à l'utilisateur de devoir reconfigurer l'outil à chaque nouvelle importation d'un fichier de vocabulaire.


## C. Objectif / valeur ajoutée

La valeur ajoutée principale de cette application réside dans l'hyper-personnalisation et le gain de temps.
Contrairement aux contenus génériques trouvés sur internet (comme les vidéos "apprendre l'anglais en dormant" sur YouTube), l'utilisateur génère un contenu qui correspond exactement à ce qu'il a besoin d'étudier ou de réviser (par exemple, ses propres erreurs grammaticales ou son propre vocabulaire). De plus, l'automatisation remplace des heures de travail de traitement manuel et de montage audio, offrant une solution "clé en main" à l'étudiant ou au professeur.

## D. Liste des contraintes

Contraintes de données : Le système doit être capable de localiser les informations pertinentes même si le fichier source contient du "bruit" ou des données inutiles. Il doit également gérer intelligemment les phrases qui mélangent plusieurs langues.

Contraintes linguistiques : Pour le japonais, le système doit impérativement pouvoir identifier et supprimer les furigana (petits caractères d'aide à la prononciation).

Contraintes matérielles (Voiture) : Les fichiers MP3 générés doivent impérativement contenir les bons tags (Titre, Interprète, Album) afin de s'afficher correctement sur les lecteurs multimédias des autoradios.

Contraintes scientifiques et R&D (Sommeil) : L'application doit s'appuyer sur la science (TMR - Réactivation Ciblée de la Mémoire) pour créer les audios nocturnes. Cela implique la contrainte technique de devoir concevoir ou s'interfacer avec un dispositif capable d'analyser le sommeil de l'utilisateur afin de tester l'efficacité de la mémorisation.