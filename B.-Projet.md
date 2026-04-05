# B. Projet
## A. Description textuelle complète

Le projet consiste à développer une application automatisée destinée à la création de supports d'apprentissage audio et vidéo personnalisés. L'outil prendra en entrée des données textuelles brutes (par exemple, un fichier Excel contenant du vocabulaire, de la grammaire, ou des phrases multilingues) et se chargera de générer des fichiers médias prêts à être consommés.

L'application est conçue pour optimiser le temps des utilisateurs en proposant des formats adaptés à des situations spécifiques : l'écoute en voiture pendant les trajets et l'écoute nocturne pendant le sommeil. Elle ciblera initialement l'apprentissage des langues (japonais, anglais, français), mais devra être conçue de manière modulaire pour s'adapter à d'autres matières comme la géographie ou l'anatomie. Le système automatisera un processus actuellement fastidieux qui implique des copier-coller manuels, l'utilisation de Google Traduction pour la synthèse vocale (TTS), et le montage de pistes sur Audacity.

## B. Maquettes ou schémas

### Diagramme de navigation global 

1. Écran d'Accueil / Import : Zone de dépôt (Drag & Drop) pour le fichier source (Texte/Excel) ou connexion à une source externe (Anki, scan d'image).

2. Écran de Paramétrage Global : Sélection des colonnes utiles, filtrage du bruit (ex: "$="), et choix de la matière/langue.

3. Sélection du Module de Sortie :

    - Voie A (Voiture) : Réglage des silences, ordre des langues (ex: Traduction puis Langue cible).

    - Voie B (Nuit/Sommeil) : Choix de la musique de fond, configuration des sons neutres (TMR).

    - Voie C (Vidéo) : Options d'affichage (ex: affichage avec ou sans furigana).

4. Écran de Génération : Barre de progression et téléchargement des fichiers finaux (MP3 avec tags mis à jour, MP4).

5. Tableau de bord (Statistiques) : Analyse du sommeil et résultats de mémorisation.

### Cartographie des fonctionnalités

- Module d'Ingestion de Données :

    - Parsing de fichiers Excel et Texte.

    - Extraction de texte depuis des images (livres scannés).

    - Nettoyage des données : traitement des phrases multilingues et suppression d'éléments spécifiques comme les furigana.

- Moteur de Génération Audio/Vidéo :

    - Génération TTS (Text-to-Speech) automatisée.

    - Montage automatisé : insertion de silences paramétrables entre les phrases et les langues.

    - Synchronisation texte/audio pour les vidéos.

- Module Autoradio :

    - Édition automatisée des balises (Tags MP3) pour l'affichage sur écran de voiture.

- Module R&D Sommeil (TMR) :

    - Association de l'audio de jour avec des audios de nuit intégrant des sons neutres.

    - Collecte de données via un dispositif d'analyse du sommeil.

## C. Objectif / valeur ajoutée

La valeur ajoutée principale de cette application réside dans l'hyper-personnalisation et le gain de temps.
Contrairement aux contenus génériques trouvés sur internet (comme les vidéos "apprendre l'anglais en dormant" sur YouTube), l'utilisateur génère un contenu qui correspond exactement à ce qu'il a besoin d'étudier ou de réviser (par exemple, ses propres erreurs grammaticales ou son propre vocabulaire). De plus, l'automatisation remplace des heures de travail de traitement manuel et de montage audio, offrant une solution "clé en main" à l'étudiant ou au professeur.

## D. Liste des contraintes

Contraintes de données : Le système doit être capable de localiser les informations pertinentes même si le fichier source contient du "bruit" ou des données inutiles. Il doit également gérer intelligemment les phrases qui mélangent plusieurs langues.

Contraintes linguistiques : Pour le japonais, le système doit impérativement pouvoir identifier et supprimer les furigana (petits caractères d'aide à la prononciation).

Contraintes matérielles (Voiture) : Les fichiers MP3 générés doivent impérativement contenir les bons tags (Titre, Interprète, Album) afin de s'afficher correctement sur les lecteurs multimédias des autoradios.

Contraintes scientifiques et R&D (Sommeil) : L'application doit s'appuyer sur la science (TMR - Réactivation Ciblée de la Mémoire) pour créer les audios nocturnes. Cela implique la contrainte technique de devoir concevoir ou s'interfacer avec un dispositif capable d'analyser le sommeil de l'utilisateur afin de tester l'efficacité de la mémorisation.