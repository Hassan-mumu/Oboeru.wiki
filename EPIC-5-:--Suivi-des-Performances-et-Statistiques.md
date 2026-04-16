[⬅️ Retour à la Liste des Epics](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)

---
## **Description et Vision d'affaires**
Cette épic donne tout son sens aux données collectées lors des sessions de révision. L'objectif est d'analyser la mémorisation de l'utilisateur pour lui fournir des indicateurs d'apprentissage utiles et actionnables. Oboeru ne se contente pas de générer des audios : c'est un véritable compagnon d'étude. En calculant le taux de rétention, en générant des graphiques de progression (Data-viz), et en faisant la distinction cruciale entre le temps passé en écoute active (devant l'écran) et en écoute passive (fichiers audio utilisés pour la voiture ou le sommeil), l'application permet à l'étudiant de visualiser le fruit de ses efforts. C'est également dans cet Epic que l'on gère l'espace "Mes Médias", qui agit comme la bibliothèque personnelle de l'utilisateur, où il peut retrouver, trier et lancer ses leçons à tout moment.


## **Fonctionnalités principales**
* **Bibliothèque "Mes Médias" :** Espace centralisé listant tous les projets générés (Audios/Vidéos), avec un système de recherche, de tri et de filtrage.
* **Calculateur de Rétention :** Algorithme analysant les résultats (Vrai/Faux) de l'Epic 4 pour établir un pourcentage de maîtrise du vocabulaire (Taux de rétention global et par leçon).
* **Tableau de bord Data-viz :** Interface visuelle (graphiques en barres, diagrammes circulaires) illustrant la charge de travail journalière et la répartition des succès/échecs.
* **Tracking de l'effort (Actif vs Passif) :** Système comptabilisant le temps passé sur l'interface de révision (Actif) par rapport au volume d'heures d'audio généré et téléchargé pour une écoute externe (Passif).


## **Enjeux Techniques et Expérience Utilisateur (UX)**
* **Requêtes de données complexes :** Le backend (PostgreSQL/FastAPI) va devoir effectuer des requêtes croisées complexes pour additionner le temps passé, regrouper les erreurs par jour, et envoyer ces calculs au frontend de manière rapide.
* **Lisibilité de la donnée (UX) :** Les statistiques ne doivent pas ressembler à un tableur Excel indigeste. Les couleurs (Vert pour le succès, Rouge pour l'erreur) et les formes doivent permettre une compréhension en moins de 3 secondes.
* **Motivation de l'utilisateur :** Le tableau de bord agit comme un moteur de motivation (Gamification légère). Voir sa barre de progression monter encourage l'étudiant à revenir réviser le lendemain.


## **Objectifs**
* **Gestion des médias :** L'Apprenant Connecté peut rechercher un projet spécifique, le modifier, le supprimer ou le télécharger depuis son espace "Mes Médias".
* **Visualisation de la Rétention :** L'application affiche clairement le pourcentage de mots maîtrisés par rapport au total des mots appris.
* **Suivi de l'activité hebdomadaire :** L'application génère un graphique représentant l'effort fourni sur les 7 derniers jours.
* **Répartition du temps :** L'application affiche clairement le quota d'heures étudiées "Activement" et "Passivement".
* **Recommandation intelligente :** Le système identifie les leçons avec le taux de rétention le plus bas et les propose dans une section "Projets à consolider" (Difficultés détectées).


## **Liste des User Stories (US)**

* **US-501 (Bibliothèque "Mes Médias") :** En tant qu'**Apprenant Connecté**, je veux voir tous mes projets générés sous forme de cartes dans un espace dédié, afin de pouvoir les retrouver facilement.
* **US-502 (Recherche et Tri) :** En tant qu'**Apprenant Connecté**, je veux pouvoir utiliser une barre de recherche et des filtres (par date, par format), afin de naviguer rapidement dans ma vaste bibliothèque de leçons.
* **US-503 (Tableau de bord de progression) :** En tant qu'**Apprenant Connecté**, je veux visualiser un graphique de mon activité d'apprentissage sur les 7 derniers jours, afin de rester motivé et de constater ma régularité.
* **US-504 (Analyse Actif vs Passif) :** En tant qu'**Apprenant Connecté**, je veux que mes statistiques différencient clairement le temps passé devant l'écran (Révision active) du temps d'écoute (Passif), afin de mieux jauger mon effort réel.
* **US-505 (Taux de rétention global) :** En tant qu'**Apprenant Connecté**, je veux connaître mon pourcentage de "Mots Maîtrisés" par rapport aux erreurs, afin de savoir si ma méthode de travail actuelle est efficace.
* **US-506 (Suggestions de révision) :** En tant qu'**Apprenant Connecté**, je veux que l'application me liste automatiquement les "Projets à consolider" (ceux où j'ai fait le plus d'erreurs), afin de cibler mes révisions intelligemment sans devoir chercher.
* **US-507 (Catégorisation par Tags) :** En tant qu'Apprenant Connecté, je veux pouvoir attribuer des étiquettes (tags) à mes leçons ou à mes lignes de vocabulaire, afin de pouvoir les regrouper et créer des sessions d'écoute thématiques.
* **US-508 (Compteur d'écoutes) :** En tant qu'Apprenant Connecté, je veux voir le nombre de fois où j'ai écouté une leçon, afin de suivre mon assiduité sur un thème précis.

[⬅️ Retour à la Liste des Epics](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)

---