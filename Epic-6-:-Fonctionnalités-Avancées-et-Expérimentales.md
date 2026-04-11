[⬅️ Retour à la Liste des Epics](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)

---

## **Description et Vision d'affaires**
Cette épic représente la vision à long terme et l'avenir de l'application Oboeru. Conçue pour aller au-delà du MVP (Minimum Viable Product - Produit Minimum Viable), elle regroupe les fonctionnalités "bonus" et expérimentales. L'objectif est de pousser l'application aux frontières des neurosciences cognitives en explorant la "Réactivation Ciblée de la Mémoire" (TMR - Targeted Memory Reactivation) pendant le sommeil, et d'élargir drastiquement les capacités d'importation de la matière. Bien que non indispensables pour la version de base, ces fonctionnalités prouvent que l'architecture logicielle a été pensée pour être évolutive (Scalable). C'est le laboratoire d'innovation du projet.


## **Fonctionnalités principales**
* **Outils cognitifs (TMR) :** Génération de pistes audios spécifiques pour la nuit, intégrant des sons neutres (cues) à un volume très bas pour stimuler la mémoire de l'utilisateur pendant son sommeil profond.
* **Analyse du sommeil :** Synchronisation de l'application avec les données d'un dispositif de suivi de sommeil externe (ex: montre connectée, bague Oura) pour croiser la qualité du sommeil avec le taux de rétention.
* **Extraction par reconnaissance visuelle (OCR) :** Utilisation de l'intelligence artificielle (ex: Tesseract) pour scanner une photo d'un manuel de cours et en extraire automatiquement le texte.
* **Compatibilité Écosystème (Anki) :** Outil de conversion permettant d'importer directement des paquets de cartes existants issus de la célèbre application Anki (`.apkg`).


## **Enjeux Techniques et Expérience Utilisateur (UX)**
* **Complexité algorithmique :** L'OCR (reconnaissance de caractères) et la manipulation de fichiers Anki compressés demandent de solides librairies backend (Python) et une excellente gestion des erreurs (ex: photo floue).
* **Intégration d'API tierces matérielles :** Récupérer des données de sommeil implique de se connecter aux API sécurisées de constructeurs externes (Google Fit, Apple Health), ce qui demande une gestion pointue des autorisations OAuth2.
* **Surcharge de l'interface (Feature Creep) :** Le grand défi UX sera d'intégrer ces options avancées (boutons de scan, paramètres TMR) sans polluer la simplicité de l'interface pour les utilisateurs qui veulent juste une utilisation basique.


## **Objectifs**
* **Importation OCR :** L'utilisateur peut uploader une image JPG/PNG, et le système en extrait les lignes de texte pour remplir le tableau de prévisualisation.
* **Importation Anki :** L'utilisateur peut glisser-déposer un fichier paquet Anki et le système le convertit automatiquement en un projet Oboeru.
* **Génération TMR :** L'utilisateur peut cocher une option "Mode Nuit/TMR" lors de la création d'un projet, ce qui ajoute un signal sonore spécifique (cue) à la piste audio.
* **Croisement de données :** Le tableau de bord affiche une corrélation entre les heures de sommeil profond détectées et le succès aux révisions du lendemain.


## **Liste des User Stories (US)**

* **US-601 (Importation OCR) :** En tant qu'**Apprenant Connecté**, je veux pouvoir scanner une photo d'une page de mon manuel de vocabulaire, afin d'éviter de devoir retaper tous les mots à la main dans un Excel.
* **US-602 (Importation Anki) :** En tant qu'**Apprenant Connecté**, je veux pouvoir importer mes paquets de révision Anki existants, afin de ne pas perdre le travail que j'ai déjà accumulé sur d'autres plateformes.
* **US-603 (Génération Audio TMR) :** En tant qu'**Apprenant Connecté**, je veux pouvoir générer une piste audio de nuit incluant des indices sonores (sons neutres), afin d'expérimenter la réactivation ciblée de la mémoire pendant mon sommeil.
* **US-604 (Connexion Dispositif Sommeil) :** En tant qu'**Apprenant Connecté**, je veux pouvoir connecter mon application à mon tracker de sommeil externe, afin d'analyser si mes nuits impactent positivement mon taux de rétention

[⬅️ Retour à la Liste des Epics](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)

---