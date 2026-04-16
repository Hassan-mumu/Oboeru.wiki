[⬅️ Retour à la Liste des Epics](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)

---
## **Description et Vision d'affaires**
Cette épic est le point d'orgue pédagogique de l'application Oboeru. Alors que les Epics précédents préparent le terrain (ingestion et génération), c'est ici que l'apprentissage réel a lieu. Cette section transforme un simple fichier multimédia passif en un véritable outil de "Rappel Actif" (Active Recall). L'objectif est de forcer l'étudiant à stimuler sa mémoire en lui posant le défi de trouver la traduction *avant* que l'application ne la donne. En associant un lecteur vidéo (ou audio) simulé, une gestion du temps stressante mais stimulante (chronomètre), et un système d'auto-évaluation binaire (Vrai/Faux), cet Epic récolte la donnée la plus précieuse de l'application : le niveau réel de mémorisation de l'utilisateur mot par mot.


## **Fonctionnalités principales**
* **Lecteur Multimédia Interactif :** Interface de lecture familière (type lecteur vidéo avec barre de progression) permettant de jouer la leçon générée, de la mettre en pause ou de passer un mot.
* **Stimulation Temporelle (Chronomètre) :** Affichage d'un timer visuel pendant les phases de silence (paramétrées à l'Epic 3) pour imposer un rythme de réflexion en mode oral.
* **Vérification Orthographique (Mode Écrit) :** Zone de saisie permettant à l'utilisateur de taper manuellement sa traduction s'il souhaite travailler l'écriture en plus de l'oral.
* **Capture de la Performance (Auto-évaluation) :** Logique interactive avec les boutons "Vrai" et "Faux" apparaissant après la révélation de la traduction, permettant de qualifier l'effort de mémorisation.


## **Enjeux Techniques et Expérience Utilisateur (UX)**
* **Synchronisation parfaite :** Le lecteur doit coordonner précisément l'audio en cours de lecture avec l'affichage à l'écran (le texte du mot, le lancement du chronomètre au moment du silence, l'apparition des boutons).
* **Charge cognitive minimale :** L'interface doit être épurée à l'extrême (comme tu l'as brillamment fait sur ta maquette Figma) pour que l'étudiant reste concentré sur son effort mental et non sur l'utilisation de l'application.
* **Collecte de données sans latence :** Chaque clic sur "Vrai" ou "Faux" doit être enregistré en mémoire de manière fluide, sans interrompre la lecture du mot suivant, pour être envoyé à la base de données en fin de session.


## **Objectifs**
* **Lecture de la session :** L'Apprenant Connecté peut lancer une session de révision active directement depuis un projet de sa bibliothèque "Mes Médias".
* **Contrôle du rythme :** L'application met visuellement en évidence le temps imparti (chronomètre) pendant le silence audio qui précède la réponse.
* **Mode Écrit (Optionnel) :** L'application propose un champ texte pour que l'utilisateur puisse vérifier son orthographe.
* **Auto-évaluation :** L'application propose un choix binaire (Vrai/Faux) dès que la réponse audio est dévoilée.
* **Enregistrement de la session :** À la fin de la leçon ou lorsque l'utilisateur quitte la session, l'application compile les résultats (nombre de réussites/échecs) pour les envoyer au moteur de statistiques (Epic 5).


## **Liste des User Stories (US)**

* **US-401 (Lecteur interactif) :** En tant qu'**Apprenant Connecté**, je veux utiliser un lecteur intégré avec des contrôles familiers (Play, Pause, Skip), afin de naviguer confortablement dans ma leçon de vocabulaire.
* **US-402 (Chronomètre visuel) :** En tant qu'**Apprenant Connecté**, je veux voir un compte à rebours s'animer pendant les secondes de silence audio, afin d'être stimulé et de trouver la traduction avant la fin du temps.
* **US-403 (Saisie textuelle / Mode Écrit) :** En tant qu'**Apprenant Connecté**, je veux pouvoir taper la traduction dans une zone de texte dédiée pendant le chronomètre, afin de m'entraîner à orthographier correctement les mots difficiles.
* **US-404 (Auto-évaluation Vrai/Faux) :** En tant qu'**Apprenant Connecté**, je veux pouvoir déclarer honnêtement si j'avais la bonne réponse ou non via des boutons "Vrai" ou "Faux", afin de mesurer la qualité de ma mémorisation.
* **US-405 (Sauvegarde de la progression) :** En tant qu'**Apprenant Connecté**, je veux que mes réussites et mes erreurs soient sauvegardées lorsque je quitte la session, afin que mon tableau de bord reflète fidèlement mes progrès.
* **US-406 (Mode Aléatoire / Shuffle) :** En tant qu'Apprenant Connecté, je veux pouvoir mélanger l'ordre de passage de mes mots (ou mélanger plusieurs leçons entre elles), afin d'éviter que mon cerveau n'apprenne l'ordre par cœur au lieu d'apprendre le vocabulaire.
* **US-407 (Inversion du sens de révision) :** En tant qu'Apprenant Connecté, je veux pouvoir choisir le sens d'écoute (ex: Traduction d'abord, puis Mot source), afin de m'entraîner à la compréhension orale dans les deux sens.

[⬅️ Retour à la Liste des Epics](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)

---