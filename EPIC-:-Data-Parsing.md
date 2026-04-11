## **Description et Vision d'affaires**
Cette épic constitue la toute première étape vitale du parcours d'apprentissage de l'utilisateur sur Oboeru : la réception et la compréhension de la matière brute. L'objectif est de transformer un simple document de travail (typiquement un fichier Excel contenant du vocabulaire) en données structurées et exploitables par le moteur de génération de l'application. Cette phase doit être transparente et rassurante : l'utilisateur fournit ses données, l'application les analyse en coulisses, puis lui présente un résumé clair pour validation avant toute génération lourde (appels API, rendu audio/vidéo). C'est le pont indispensable entre la théorie (le fichier de l'étudiant) et la pratique (le support d'apprentissage interactif).

## **Fonctionnalités principales**

* **Interface d'importation intuitive :** Zone de "Drag & Drop" (glisser-déposer) et sélecteur de fichiers classiques pour uploader les documents textuels (Excel, CSV).
* **Traitement et Extraction (Backend) :** Utilisation de la librairie Pandas en Python pour lire, nettoyer et structurer les données brutes extraites du fichier utilisateur.
* **Analyse et Mapping des données :** Détection intelligente (ou manuelle) des colonnes pour différencier la langue source (ex: Japonais) de la traduction cible (ex: Français).
* **Prévisualisation interactive :** Affichage d'un tableau récapitulatif (Data-Grid) permettant à l'utilisateur de vérifier l'exactitude de l'extraction avant de valider la création du projet.



## **Enjeux Techniques et Expérience Utilisateur (UX)**

* **Accessibilité et Fluidité :** Le système de glisser-déposer doit être visuellement clair, réactif, et indiquer immédiatement les formats de fichiers acceptés.
* **Robustesse technique :** Le script de parsing (Pandas) doit être capable de gérer des fichiers Excel potentiellement mal formatés (lignes vides, entêtes manquants, colonnes inversées) sans faire crasher l'application.
* **Réassurance visuelle (UX) :** Le tableau de prévisualisation est crucial. Il abaisse la charge cognitive de l'utilisateur en lui prouvant visuellement que l'application a "compris" son fichier, évitant ainsi la génération de fichiers audios erronés.
* **Gestion des erreurs :** Si le fichier est invalide, l'application doit intercepter l'erreur et renvoyer un message clair et humain (ex: "Fichier vide" ou "Format .docx non supporté, veuillez fournir un Excel").


## **Objectifs**

* **Importation de fichier :** Un utilisateur peut uploader un fichier Excel en le glissant-déposant sur la zone prévue ou en parcourant ses dossiers locaux.
* **Lecture des données (Backend) :** Le système lit et extrait le contenu du fichier de manière asynchrone sans altérer le document d'origine de l'utilisateur.
* **Identification des colonnes :** Le système repère quelle colonne correspond au mot à apprendre et laquelle correspond à la traduction (avec la possibilité pour l'utilisateur de corriger ce choix).
* **Prévisualisation :** L'utilisateur peut consulter un tableau affichant les mots extraits ainsi que le nombre total de paires de vocabulaire identifiées.
* **Validation ou Rejet :** L'utilisateur peut valider que le tableau est correct pour passer à l'étape de génération, ou annuler l'opération pour importer un fichier corrigé.


## **Liste des User Stories (US)**

* **US-201 (Interface d'importation / Drag & Drop) :** En tant qu'utilisateur, je veux pouvoir glisser-déposer mon fichier Excel dans une zone dédiée afin de l'importer facilement dans l'application.
* **US-202 (Lecture du fichier / Backend) :** En tant que système (backend), je dois pouvoir lire le fichier uploadé via Pandas et le convertir en une structure de données exploitable (dictionnaire/JSON).
* **US-203 (Identification et Mapping des colonnes) :** En tant qu'utilisateur, je veux que le système me permette de vérifier (ou de sélectionner manuellement) quelle colonne contient la langue source et laquelle contient la traduction.
* **US-204 (Prévisualisation des données) :** En tant qu'utilisateur, je veux voir un tableau récapitulatif listant mes mots importés afin de m'assurer que l'extraction s'est bien déroulée avant de lancer la génération audio.
* **US-205 (Gestion des erreurs d'importation) :** En tant qu'utilisateur, je veux recevoir un message d'erreur clair si j'importe un fichier non supporté, vide ou corrompu, afin de comprendre pourquoi l'importation a échoué.
