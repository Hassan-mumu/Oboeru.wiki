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

### [Epic 7 : Administration et Analyse Globale](https://github.com/Hassan-mumu/Oboeru/wiki/EPIC-7-:-Administration-et-Suivi-de-la-platforme-Globale)

C'est l'Epic dédié à la supervision et à la gestion globale du SaaS, pensé exclusivement pour l'administrateur du système (moi, en tant que créateur) et non pour l'utilisateur final. L'objectif ici est d'avoir une vue d'ensemble sur la santé de l'application : observer les grandes tendances d'utilisation, suivre la montée en charge des serveurs, comptabiliser le nombre d'inscriptions ou le volume d'audios générés par mois. Ces métriques globales et anonymisées me permettront de comprendre comment le produit vit réellement, de repérer d'éventuels goulets d'étranglement techniques, et de prendre des décisions chiffrées pour l'évolution future de la plateforme, tout en garantissant un service toujours fluide et stable pour les utilisateurs.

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


---

#### Liste des US triée par ordre des priorité

* **TT-001 (Initialisation des dépôts) :** En tant qu'**Administrateur**, je veux initialiser les projets Next.js et FastAPI avec Git, afin de versionner mon code et d'avoir ma structure de base.
* **TT-003 (Variables d'environnement) :** En tant qu'**Administrateur**, je veux implémenter la gestion des fichiers `.env` ignorés par Git (`.gitignore`), afin de sécuriser mes futures clés d'API externes et mots de passe.
* **US-202 (Lecture et extraction automatique) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux que le contenu de mon document soit extrait instantanément, afin que je puisse passer à l'étape de configuration sans attendre de longs temps de chargement.
* **US-301 (Conversion Text-to-Speech) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux que mes textes importés soient convertis en voix naturelles via une API, afin d'obtenir un support de prononciation de haute qualité.
* **US-302 (Gestion des silences - Statique) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux pouvoir définir la durée des silences (en secondes) insérés entre les mots, afin d'avoir suffisamment de temps pour réfléchir à la traduction pendant que je conduis.
* **US-303 (Assemblage et Exportation Audio - Statique) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux obtenir un fichier MP3 unique qui compile toutes mes phrases et mes silences, afin de pouvoir l'écouter en continu.
* **US-304 (Édition des Tags MP3) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux que le fichier généré contienne les bonnes métadonnées (titre de la leçon), afin qu'il s'affiche correctement sur l'écran de mon autoradio ou de mon téléphone.
* **TT-004 (Configuration réseau / CORS) :** En tant qu'**Administrateur**, je veux configurer les politiques CORS sur mon serveur FastAPI, afin que mon interface Next.js soit autorisée à lui envoyer des données.
* **US-201 (Interface d'importation / Drag & Drop) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux pouvoir glisser-déposer mon fichier Excel dans une zone dédiée afin de l'importer facilement dans l'application.
* **US-203 (Identification et Mapping des colonnes) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux pouvoir vérifier et sélectionner manuellement quelle colonne contient la langue source et laquelle contient la traduction, afin d'éviter une inversion dans mes fichiers audios.
* **US-204 (Prévisualisation des données) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux voir un tableau récapitulatif listant 
mes mots importés, afin de m'assurer que l'extraction s'est bien déroulée avant de lancer la génération.
* **[NOUVEAU] US-206 (Aperçu audio lors de la configuration) :** En tant qu'**Apprenant Connecté**, je veux pouvoir écouter un échantillon audio d'une de mes lignes pendant le paramétrage, afin de vérifier que la voix, l'accent et le silence me conviennent avant de valider toute la leçon.
* **[NOUVEAU] US-207 (Interface des Paramètres Audio) :** En tant qu'Apprenant Connecté, je veux disposer d'un formulaire visuel (curseurs, menus déroulants) sur ma page de configuration, afin de pouvoir ajuster facilement la voix, la vitesse et les silences avant de lancer la génération.
* **[NOUVEAU] US-208 (Interface des Paramètres de Sortie) :** En tant qu'Apprenant Connecté, je veux disposer d'un bloc "Paramètres de Sortie" avec des options d'export et un bouton de validation, afin de finaliser ma configuration avant de lancer la création de la leçon.
* **[NOUVEAU] US-209 (Intégration et Génération du fichier MP3 final) :** En tant qu'Apprenant Connecté, je veux qu'au clic sur le bouton "Générer la leçon", l'application rassemble toutes mes données et me télécharge le MP3 final, afin de pouvoir l'écouter dans ma voiture.
* **US-205 (Gestion des erreurs d'importation) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux recevoir un message d'erreur clair si j'importe un fichier non supporté ou corrompu, afin de comprendre pourquoi l'importation a échoué et de pouvoir corriger mon fichier.
* **US-306 (Indicateur de chargement / UX) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux voir une barre de progression pendant la création de mon fichier, afin d'être rassuré sur le fait que l'application traite ma demande.
* **TT-002 (Conteneurisation Base de Données) :** En tant qu'**Administrateur**, je veux configurer un fichier `docker-compose.yml` pour PostgreSQL, afin d'avoir une base de données de développement isolée et facile à lancer.
* **US-101 (Inscription classique) :** En tant qu'**Utilisateur Visiteur**, je veux pouvoir créer un compte avec mon adresse e-mail et un mot de passe sécurisé afin d'accéder à l'application et sauvegarder mes futures données.
* **US-102 (Connexion classique) :** En tant qu'**Apprenant Connecté**, je veux pouvoir me connecter avec mon e-mail et mon mot de passe afin de retrouver mon espace personnel.
* **US-104 (Déconnexion sécurisée) :** En tant qu'**Apprenant Connecté**, je veux pouvoir me déconnecter de ma session afin de protéger mes données si j'utilise un ordinateur public.
* **US-106 (Gestion des informations du profil) :** En tant qu'**Apprenant Connecté**, je veux pouvoir consulter et modifier mes informations personnelles (Nom complet, e-mail) depuis ma page profil afin de les maintenir à jour.
* **US-107 (Configuration des préférences globales) :** En tant qu'**Apprenant Connecté**, je veux pouvoir définir mes réglages de génération par défaut dans mon profil afin qu'ils soient appliqués automatiquement à mes futurs projets.
* **[PIVOT] US-303b (Sauvegarde en Collection Dynamique) :** En tant qu'**Apprenant Connecté**, je veux que ma leçon soit sauvegardée en base de données comme une collection de petits fichiers audios indépendants plutôt qu'un seul gros bloc, afin de permettre une lecture modulable ultérieure.
* **US-501 (Bibliothèque "Mes Médias") :** En tant qu'**Apprenant Connecté**, je veux voir tous mes projets générés sous forme de cartes dans un espace dédié, afin de pouvoir les retrouver facilement.
* **US-502 (Recherche et Tri) :** En tant qu'**Apprenant Connecté**, je veux pouvoir utiliser une barre de recherche et des filtres (par date, par format), afin de naviguer rapidement dans ma vaste bibliothèque de leçons.
* **[NOUVEAU] US-507 (Catégorisation par Tags) :** En tant qu'**Apprenant Connecté**, je veux pouvoir attribuer des étiquettes (tags) à mes leçons ou à mes lignes de vocabulaire, afin de pouvoir les regrouper et créer des sessions d'écoute thématiques.
* **US-401 (Lecteur interactif) :** En tant qu'**Apprenant Connecté**, je veux utiliser un lecteur intégré avec des contrôles familiers (Play, Pause, Skip), afin de naviguer confortablement dans ma leçon de vocabulaire.
* **[PIVOT] US-302b (Gestion dynamique des silences via Lecteur) :** En tant qu'**Apprenant Connecté**, je veux que le lecteur gère le temps de pause dynamiquement entre chaque mot, afin de pouvoir modifier la durée du silence à la volée sans avoir à regénérer la leçon.
* **US-402 (Chronomètre visuel) :** En tant qu'**Apprenant Connecté**, je veux voir un compte à rebours s'animer pendant les secondes de silence audio, afin d'être stimulé et de trouver la traduction avant la fin du temps.
* **[NOUVEAU] US-406 (Mode Aléatoire / Shuffle) :** En tant qu'**Apprenant Connecté**, je veux pouvoir mélanger l'ordre de passage de mes mots (ou mélanger plusieurs leçons entre elles), afin d'éviter que mon cerveau n'apprenne l'ordre par cœur.
* **[NOUVEAU] US-407 (Inversion du sens de révision) :** En tant qu'**Apprenant Connecté**, je veux pouvoir choisir le sens d'écoute (ex: Traduction d'abord, puis Mot source), afin de m'entraîner à la compréhension orale dans les deux sens.
* **US-404 (Auto-évaluation Vrai/Faux) :** En tant qu'**Apprenant Connecté**, je veux pouvoir déclarer honnêtement si j'avais la bonne réponse ou non via des boutons "Vrai" ou "Faux", afin de mesurer la qualité de ma mémorisation.
* **US-405 (Sauvegarde de la progression) :** En tant qu'**Apprenant Connecté**, je veux que mes réussites et mes erreurs soient sauvegardées lorsque je quitte la session, afin que mon tableau de bord reflète fidèlement mes progrès.
* **US-403 (Saisie textuelle / Mode Écrit) :** En tant qu'**Apprenant Connecté**, je veux pouvoir taper la traduction dans une zone de texte dédiée pendant le chronomètre, afin de m'entraîner à orthographier correctement les mots difficiles.
* **US-503 (Tableau de bord de progression) :** En tant qu'**Apprenant Connecté**, je veux visualiser un graphique de mon activité d'apprentissage sur les 7 derniers jours, afin de rester motivé et de constater ma régularité.
* **US-505 (Taux de rétention global) :** En tant qu'**Apprenant Connecté**, je veux connaître mon pourcentage de "Mots Maîtrisés" par rapport aux erreurs, afin de savoir si ma méthode de travail actuelle est efficace.
* **US-504 (Analyse Actif vs Passif) :** En tant qu'**Apprenant Connecté**, je veux que mes statistiques différencient clairement le temps passé devant l'écran (Révision active) du temps d'écoute (Passif), afin de mieux jauger mon effort réel.
* **US-506 (Suggestions de révision) :** En tant qu'**Apprenant Connecté**, je veux que l'application me liste automatiquement les "Projets à consolider" (ceux où j'ai fait le plus d'erreurs), afin de cibler mes révisions intelligemment sans devoir chercher.
* **[NOUVEAU] US-508 (Compteur d'écoutes) :** En tant qu'**Apprenant Connecté**, je veux voir le nombre de fois où j'ai écouté une leçon, afin de suivre mon assiduité sur un thème précis.
* **[NOUVEAU] US-701 (Dashboard Administrateur) :** En tant qu'**Administrateur**, je veux avoir accès à un tableau de bord global listant les tendances d'utilisation (nombre d'inscriptions, leçons les plus générées, volume d'appels API), afin d'analyser la santé, les coûts et l'attractivité de l'application.
* **[NOUVEAU] US-702 (Sécurisation de l'espace Admin) :** En tant qu'**Administrateur**, je veux qu'une barrière de sécurité empêche catégoriquement les utilisateurs normaux d'accéder aux routes et aux données de l'interface d'administration, afin de protéger les données globales du SaaS.
* **TT-005 (Pipeline d'intégration CI/CD) :** En tant qu'**Administrateur**, je veux créer un fichier de configuration GitHub Actions de base, afin que mes futurs tests unitaires (Pytest/Jest) se lancent automatiquement à chaque *commit*.
* **US-103 (Authentification SSO) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux pouvoir m'inscrire ou me connecter en un clic via mon compte Google afin de gagner du temps.
* **US-105 (Récupération de compte) :** En tant qu'**Apprenant Connecté** ayant oublié mon mot de passe, je veux pouvoir recevoir un lien sécurisé par e-mail afin de le réinitialiser.
* **US-108 (Gestion de l'abonnement / Type de compte) :** En tant qu'**Apprenant Connecté**, je veux pouvoir visualiser mon type de plan actuel (ex: Plan Étudiant) depuis mon profil.
* **US-109 (Suppression définitive du compte) :** En tant qu'**Apprenant Connecté**, je veux pouvoir supprimer définitivement mon compte et toutes les données et médias qui y sont associés afin de protéger ma vie privée.
* **US-305 (Génération Vidéo / MP4) :** En tant qu'**Apprenant Connecté**, je veux pouvoir opter pour la génération d'une vidéo synchronisée avec le texte, afin de stimuler ma mémoire visuelle en plus de mon écoute.
* **US-601 (Importation OCR) :** En tant qu'**Apprenant Connecté**, je veux pouvoir scanner une photo d'une page de mon manuel de vocabulaire, afin d'éviter de devoir retaper tous les mots à la main dans un Excel.
* **US-602 (Importation Anki) :** En tant qu'**Apprenant Connecté**, je veux pouvoir importer mes paquets de révision Anki existants, afin de ne pas perdre le travail que j'ai déjà accumulé sur d'autres plateformes.
* **[NOUVEAU] SPIKE-001 (Étude sur la Répétition Espacée - SRS) :** En tant que **Développeur**, je dois faire des recherches sur les algorithmes de Répétition Espacée (type Anki / SuperMemo) et comment les adapter à un format purement audio, afin de proposer une architecture technique viable pour de futures US d'apprentissage intelligent.
* **US-603 (Génération Audio TMR) :** En tant qu'**Apprenant Connecté**, je veux pouvoir générer une piste audio de nuit incluant des indices sonores (sons neutres), afin d'expérimenter la réactivation ciblée de la mémoire pendant mon sommeil.
* **US-604 (Connexion Dispositif Sommeil) :** En tant qu'**Apprenant Connecté**, je veux pouvoir connecter mon application à mon tracker de sommeil externe, afin d'analyser si mes nuits impactent positivement mon taux de rétention.


 (cf.Backlogs du projet pour plus de détails sur les US) : 