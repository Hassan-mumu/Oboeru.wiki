[⬅️ Retour à la Liste des Epics](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)

---

## **Description et Vision d'affaires**
Cette épic constitue la toute première étape vitale du parcours d'apprentissage sur Oboeru : la réception et la compréhension de la matière brute. L'objectif est de transformer un simple document de travail (typiquement un fichier Excel contenant du vocabulaire) en données structurées et exploitables par le moteur de génération de l'application. Cette phase doit être transparente et rassurante : l'**Utilisateur Visiteur** ou l'**Apprenant Connecté** fournit ses données, l'application les analyse en coulisses, puis lui présente un résumé clair pour validation avant toute génération lourde (appels API, rendu audio/vidéo). C'est le pont indispensable entre la théorie (le fichier de l'étudiant) et la pratique (le support d'apprentissage interactif).

## **Fonctionnalités principales**
* **Interface d'importation intuitive :** Zone de "Drag & Drop" (glisser-déposer) et sélecteur de fichiers classiques pour uploader les documents textuels (Excel, CSV).
* **Traitement et Extraction (Backend) :** Utilisation de la librairie Pandas en Python pour lire, nettoyer et structurer les données brutes extraites du fichier utilisateur.
* **Analyse et Mapping des données :** Détection intelligente (ou manuelle) des colonnes pour différencier la langue source (ex: Japonais) de la traduction cible (ex: Français).
* **Prévisualisation interactive :** Affichage d'un tableau récapitulatif (Data-Grid) permettant à l'utilisateur de vérifier l'exactitude de l'extraction avant de valider la création du projet.

## **Enjeux Techniques et Expérience Utilisateur (UX)**
* **Accessibilité et Fluidité :** Le système de glisser-déposer doit être visuellement clair, réactif, et indiquer immédiatement les formats de fichiers acceptés.
* **Robustesse technique :** Le script de parsing (Pandas) doit être capable de gérer des fichiers Excel potentiellement mal formatés (lignes vides, entêtes manquants, colonnes inversées) sans faire crasher l'application.
* **Réassurance visuelle (UX) :** Le tableau de prévisualisation est crucial. Il abaisse la charge cognitive de l'**Utilisateur Visiteur** et de l'**Apprenant Connecté** en lui prouvant visuellement que l'application a "compris" son fichier, évitant ainsi la génération de fichiers audios erronés.
* **Gestion des erreurs :** Si le fichier est invalide, l'application doit intercepter l'erreur et renvoyer un message clair et humain (ex: "Fichier vide" ou "Format .docx non supporté, veuillez fournir un Excel").

## **Objectifs**
* **Importation de fichier :** Un **Utilisateur Visiteur** ou un **Apprenant Connecté** peut uploader un fichier Excel en le glissant-déposant sur la zone prévue ou en parcourant ses dossiers locaux.
* **Lecture des données (Backend) :** Le système lit et extrait le contenu du fichier de manière asynchrone sans altérer le document d'origine.
* **Identification des colonnes :** Le système repère quelle colonne correspond au mot à apprendre et laquelle correspond à la traduction (avec la possibilité pour l'utilisateur de corriger ce choix).
* **Prévisualisation :** L'**Utilisateur Visiteur** ou l'**Apprenant Connecté** peut consulter un tableau affichant les mots extraits ainsi que le nombre total de paires de vocabulaire identifiées.
* **Validation ou Rejet :** L'**Utilisateur Visiteur** ou l'**Apprenant Connecté** peut valider que le tableau est correct pour passer à l'étape de génération, ou annuler l'opération pour importer un fichier corrigé.

## **Liste des User Stories (US)**
* **US-201 (Interface d'importation / Drag & Drop) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux pouvoir glisser-déposer mon fichier Excel dans une zone dédiée afin de l'importer facilement dans l'application.
* **US-202 (Lecture et extraction automatique) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux que le contenu de mon document soit extrait instantanément, afin que je puisse passer à l'étape de configuration sans attendre de longs temps de chargement.
* **US-203 (Identification et Mapping des colonnes) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux pouvoir vérifier et sélectionner manuellement quelle colonne contient la langue source et laquelle contient la traduction, afin d'éviter une inversion dans mes fichiers audios.
* **US-203*b* (Identification et Mapping des colonnes) :** *Cette US couvre déjà le retour de la cliente sur la sélection de la colonne source.* Il faut juste s'assurer que l'interface permettra bien de dire "La colonne A est le Japonais, la B est le Français".
* **US-204 (Prévisualisation des données) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux voir un tableau récapitulatif listant mes mots importés, afin de m'assurer que l'extraction s'est bien déroulée avant de lancer la génération.
* **US-205 (Gestion des erreurs d'importation) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux recevoir un message d'erreur clair si j'importe un fichier non supporté ou corrompu, afin de comprendre pourquoi l'importation a échoué et de pouvoir corriger mon fichier.
* **US-206 (Aperçu audio lors de la configuration) :** En tant qu'Apprenant Connecté, je veux pouvoir écouter un échantillon audio d'une de mes lignes pendant le paramétrage, afin de vérifier que la voix, l'accent et le silence me conviennent avant de valider toute la leçon.
* **US-207 (Interface des Paramètres Audio) :** En tant qu'Apprenant Connecté, je veux disposer d'un formulaire visuel (curseurs, menus déroulants) sur ma page de configuration, afin de pouvoir ajuster facilement la voix, la vitesse et les silences avant de lancer la génération.
* **US-208 (Interface des Paramètres de Sortie) :** En tant qu'Apprenant Connecté, je veux disposer d'un bloc "Paramètres de Sortie" avec des options d'export et un bouton de validation, afin de finaliser ma configuration avant de lancer la création de la leçon.
* **US-209 (Intégration et Génération du fichier MP3 final) :** En tant qu'Apprenant Connecté, je veux qu'au clic sur le bouton "Générer la leçon", l'application rassemble toutes mes données et me télécharge le MP3 final, afin de pouvoir l'écouter dans ma voiture.

[⬅️ Retour à la Liste des Epics](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)

---