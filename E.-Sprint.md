# 5. Sprints (Phases de Développement)

*Note : Étant donné que ce projet (TFE) est réalisé en solo, la notion de "Sprint" classique de Scrum a été adaptée pour correspondre aux 6 grandes phases de développement du projet. Le suivi quotidien s'apparente à un journal de bord de développement personnel.*

## A. Planification et Bilan des Sprints (Attentes vs Réalité)

> - **Objectif :** Comparer ce qui était prévu en début de phase avec ce qui a été réellement codé à la fin.
> - **Règle d'or :** Si une US n'est pas terminée, elle bascule automatiquement dans le Sprint suivant (la Réalité du Sprint N devient le Prévu du Sprint N+1).

| Phase / Sprint | US Prévues (Attentes) | US Réalisées (Réalité) | Points/Heures (Prévu vs Réel) | Déroulement / Apprentissages / Ajustements |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1 : Le Socle et le PoC** | - TT-001 : Dépôts & Architecture<br>- TT-003 : Sécurité (.env)<br>- US-202 : Parsing Excel avec Pandas<br>- US-301 : TTS via OpenAI<br>- US-302 : Silences avec Pydub<br>- US-303 : Assemblage audio<br>- US-304 : Édition Tags MP3 | *(À remplir à la fin de la phase)* | Prévu : ~XX pts<br>Réel : *(À remplir)* | **Déroulement :** *(Ex: Choix d'OpenAI au lieu de Google)*<br>**Ajustements :** *(Ex: L'US-304 a été repoussée pour gagner du temps)* |
| **Phase 2 : Le Produit Minimum Viable** | - TT-004 : Config réseau (CORS)<br>- US-201 : Drag & Drop<br>- US-203 : Mapping des colonnes<br>- US-204 : Prévisualisation<br>- US-205 : Gestion d'erreurs<br>- US-306 : UI de chargement | | | |
| **Phase 3 : Écosystème SaaS** | - TT-002 : Docker DB<br>- US-101 : Inscription<br>- US-102 : Connexion<br>- US-104 : Déconnexion<br>- US-106 : Profil<br>- US-107 : Préférences globales<br>- US-501 : Bibliothèque Médias<br>- US-502 : Recherche/Tri | | | |
| **Phase 4 : Apprentissage (Active Recall)** | - US-401 : Lecteur interactif<br>- US-402 : Chronomètre<br>- US-403 : Saisie textuelle<br>- US-404 : Auto-évaluation<br>- US-405 : Sauvegarde scores | | | |
| **Phase 5 : Data-viz et Statistiques** | - US-503 : Tableau 7 jours<br>- US-504 : Actif vs Passif<br>- US-505 : Taux de rétention<br>- US-506 : Suggestions de révision | | | |
| **Phase 6 : Polish et Bonus (R&D)** | - TT-005 : CI/CD Pipeline<br>- US-103 : Authentification Google<br>- US-105 : Mot de passe oublié<br>- US-108 : Abonnements<br>- US-109 : Suppression compte<br>- US-305 : Vidéo MP4<br>- Épic 6 : Expérimental | | | |


## B. Suivi Quotidien (Dev Log Personnel)

> - **Objectif :** Remplacer le Daily Scrum d'équipe par un suivi de la régularité et de la résolution des points bloquants.
> - Quand as-tu travaillé ? Sur quels outils as-tu documenté tes avancées (ex: GitHub Projects, Notion) ? As-tu eu besoin d'aide externe (Documentation, IA, Professeurs) ?

| Phase / Sprint | Organisation du temps de travail | Outils de suivi des tâches | Difficultés techniques & Solutions trouvées |
| :--- | :--- | :--- | :--- |
| **Phase 1** | *(Ex: Sessions de 2h tous les soirs après les cours + 4h le samedi matin)* | GitHub Projects (Kanban)<br>Branches GitFlow | *(Ex: Problème d'importation de la clé API, résolu en chargeant dotenv localement dans le service).* |
| **Phase 2** | | | |
| **Phase 3** | | | |
| **Phase 4** | | | |
| **Phase 5** | | | |
| **Phase 6** | | | |


## C. Revues de Sprint (Démos & Validation)

> - **Objectif :** Obtenir des retours extérieurs (Cliente, Rapporteur, Pairs) pour s'assurer qu'on ne développe pas dans la mauvaise direction.
> - Les maquettes et le code ne comptent pas ici : on ne montre que le **résultat fonctionnel**.

| Phase / Sprint | Public cible de la Démo (Qui ?) | Déroulement & Ce qui a été montré | Retours & Avis (Client/Rapporteur) | Impact sur le Sprint suivant |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1** | Cliente (Mme Vrooman)/Rapporteur (Louis Van Dormael) | Démo de la maquette + Poc fonctionnel | temps de transition trop long, ajouts de tags(catégoriser l'audio), pouvoir mélanger les phrases dans les leçons (tager les lignes), pendant la phase de configuration avoir un aperçue de l'audio, pouvoir sélectionner la colonne source , inverser le sens de révision, avoir le nombre d'écoute sur une des leçons, se renseigner sur l'étude par répétition, se renseigner, ajouter une page dashboard des suivis utilisateurs pour observer les tendances de l'aplication.  | modification de la façon dont sont généré les audio, c'est une collection de phrase qui concatène l'audio à l'écoute, ainsi il est possible de randomiser les mots et également de les mélanger avec d'autres audios.  |
| **Phase 2** | Rapporteur du TFE | | | |
| **Phase 3** | Pairs / Étudiants testeurs | | | |
| **Phase 4** | Cliente (Mme Vroman) | | | |
| **Phase 5** | Rapporteur du TFE | | | |
| **Phase 6** | Validation finale | | | |


## D. Rétrospective Personnelle (Amélioration Continue)

> - **Objectif :** Prendre du recul sur ses propres méthodes de travail après chaque phase.
> - Est-ce que mes estimations de temps étaient bonnes ? Qu'est-ce qui m'a fait perdre du temps ? Comment m'améliorer pour le Sprint suivant ?

| Phase / Sprint | Gestion du temps (Vélocité) | Points positifs (Ce que je garde) | Axes d'amélioration (Ce que je dois changer) |
| :--- | :--- | :--- | :--- |
| **Phase 1** | *(Ex: Sous-estimé, l'installation de Pydub a pris plus de temps que prévu)* | *(Ex: La séparation stricte en branches GitFlow m'a évité de casser le code principal)* | *(Ex: Arrêter de coder sans relire la documentation officielle avant. Lire la doc de Next.js avant la Phase 2)* |
| **Phase 2** | | | |
| **Phase 3** | | | |
| **Phase 4** | | | |
| **Phase 5** | | | |
| **Phase 6** | | | |
