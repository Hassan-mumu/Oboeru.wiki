# 5. Sprints (phases de développement)

*Note : comme ce TFE est réalisé seul, le principe de sprint Scrum a été adapté aux 6 grandes phases du projet jusqu'à l'échéance du **4 janvier 2027**. Le suivi quotidien prend la forme d'un journal de développement personnel.*

---

## A. Planification et bilan des sprints (attentes vs réalité)

> - **Objectif :** comparer ce qui était prévu en début de phase avec ce qui a réellement été livré à la fin.
> - **Règle d'adaptation :** si une US n'est pas terminée à temps, elle bascule dans la phase suivante, ou passe en évolutions futures si elle n'est pas indispensable pour la remise du 4 janvier 2027.

| Phase / Sprint (période) | US prévues (attentes) | US réalisées (réalité) | Points / Heures (prévu vs réel) | Déroulement, apprentissages et ajustements |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1 : Preuve de concept et maquettes**<br>*(16 mars - 19 avril 2026)*<br>**Statut : Terminée** | - TT-001 : Dépôts et structure<br>- TT-003 : Gestion des secrets (`.env`)<br>- US-202 : Extraction Excel avec Pandas<br>- US-301 : Synthèse vocale externe<br>- US-302 : Silences avec Pydub<br>- US-303 : Assemblage MP3<br>- US-304 : Balises ID3 | - TT-001<br>- TT-003<br>- US-202<br>- US-301 (OpenAI `tts-1`)<br>- US-302<br>- US-303<br>- US-304<br>- Maquettes Figma complètes | Prévu : ~26 pts<br>Réel : 26 pts *(à ajuster selon Clockify)* | **Déroulement :** choix d'OpenAI `tts-1` face à Google Cloud pour le naturel de la voix. Maquettes validées avec la cliente le 16/04.<br>**Ajustements :** la démo a entraîné un pivot majeur (**US-303b** : stockage par segments audio individuels) et l'ajout des US-206 à US-209, US-406, US-407, US-507, US-508 et US-701/702. |
| **Phase 2 : Produit minimum viable (MVP)**<br>*(20 avril - 18 octobre 2026)*<br>**Statut : Terminée** | - TT-004 : Configuration CORS<br>- US-201 : Glisser-déposer<br>- US-203 : Sélection des colonnes<br>- US-204 : Prévisualisation<br>- US-205 : Gestion des erreurs<br>- US-206 : Aperçu vocal *(ajout)*<br>- US-207 : Paramètres audio *(ajout)*<br>- US-208 : Paramètres de sortie *(ajout)*<br>- US-209 : Export MP3 *(ajout)*<br>- US-306 : Progression en direct | - TT-004<br>- US-201<br>- US-203<br>- US-204<br>- US-205<br>- US-206<br>- US-207<br>- US-208<br>- US-209<br>- US-306 (flux SSE temps réel) | Prévu : ~34 pts<br>Réel : 34 pts *(à ajuster selon Clockify)* | **Déroulement :** MVP complet et fonctionnel de bout en bout (Next.js + FastAPI), avec suivi temps réel par **Server-Sent Events (SSE)**.<br>**Ajustements :** les ajouts issus de la Phase 1 ont allongé cette phase mais ont consolidé le parcours visiteur. En fin de phase, les retours de la rapporteuse sur le cahier des charges ont déclenché une reprise complète du dossier d'analyse. |
| **Phase 3 : Analyse complète, base de données, comptes et bibliothèque**<br>*(Prévu : 19 oct. - 13 déc. 2026)*<br>*(Recalé : 19 oct. - 21 déc. 2026)*<br>**Statut : En cours (décalée d'environ 1 mois sur le code)** | - TT-002 : Docker PostgreSQL<br>- Reprise du cahier des charges et rédaction du dossier d'analyse complet<br>- Modèles SQLAlchemy (`database.py`, `models/`)<br>- US-101 / 102 / 104 : Authentification JWT<br>- US-106 / 107 : Profil et préférences<br>- US-303b : Sauvegarde par segments<br>- US-501 / 502 / 507 : Bibliothèque, recherche, tri et étiquettes | **Réalisé au 15/12 :**<br>- TT-002 *(19/10)*<br>- Reprise complète du cahier des charges et des US (scénarios Gherkin)<br>- Modélisation MCD / MLD (10 tables)<br>- Dossier d'analyse finalisé (Parties 1 à 6, Annexes A et B)<br>**En cours (15/12 - 21/12) :**<br>- SQLAlchemy, Auth JWT, profil, US-303b, bibliothèque et étiquettes | Prévu : ~38 pts<br>Réalisé au 15/12 : ~12 pts *(hors charge rédactionnelle)*<br>Reste à coder : ~26 pts | **Déroulement :** la partie développement de la Phase 3 a été repoussée d'environ un mois afin de répondre aux remarques de la rapporteuse et de terminer un dossier d'analyse complet et cohérent avant de coder la suite.<br>**Ajustements :** reprise du code le 15 décembre avec un planning resserré jusqu'au 4 janvier, en appliquant une priorisation stricte en cas de blocage. |
| **Phase 4 : Lecteur interactif et révision active**<br>*(Recalé : 22 - 27 décembre 2026)*<br>**Statut : Planifiée** | - US-302b : Silences dynamiques<br>- US-401 : Lecteur interactif<br>- US-402 : Chronomètre visuel<br>- US-403 : Saisie écrite<br>- US-404 : Auto-évaluation Vrai/Faux<br>- US-405 : Sauvegarde des scores<br>- US-406 : Mode aléatoire<br>- US-407 : Inversion du sens | *(À compléter au 27/12/2026)* | Prévu : ~26 pts<br>Réel : *(À compléter)* | **Ajustements prévus :** priorité au cœur du lecteur (`US-302b`, `US-401`, `US-402`, `US-404`, `US-405`). Si le temps manque, la saisie écrite (`US-403`) ou certaines options secondaires peuvent être reportées sans bloquer la Phase 5. |
| **Phase 5 : Statistiques et administration**<br>*(Recalé : 28 - 31 décembre 2026)*<br>**Statut : Planifiée** | - US-503 : Activité sur 7 jours<br>- US-504 : Actif vs passif<br>- US-505 : Taux de rétention<br>- US-506 : Suggestions de révision<br>- US-508 : Compteur d'écoutes<br>- US-701 : Tableau de bord admin<br>- US-702 : Protection RBAC | *(À compléter au 31/12/2026)* | Prévu : ~21 pts<br>Réel : *(À compléter)* | **Ajustements prévus :** les tables analytiques étant posées en Phase 3, cette phase se concentre sur les requêtes d'agrégation SQL, les graphiques clés et la sécurisation de l'espace administrateur. |
| **Phase 6 : Qualité, RGPD et livraison**<br>*(Recalé : 1er - 4 janvier 2027)*<br>**Statut : Planifiée** | **Prioritaire (livraison 04/01) :**<br>- US-109 : Suppression de compte en cascade (RGPD)<br>- TT-005 : Tests ciblés (Pytest, Jest, Playwright) et pipeline GitHub Actions<br>- Déploiement et recette finale<br>**Hors périmètre du 04/01 (évolutions futures) :**<br>- TT-006 (cache audio), US-103, US-105, US-108, US-305, SPIKE-001, US-601 à US-604 | *(À compléter au 04/01/2027)* | Prévu (prioritaire) : ~13 pts<br>Réel : *(À compléter)* | **Ajustements prévus :** suite à la discussion de faisabilité avec la rapporteuse, les fonctionnalités avancées et bonus sont clairement maintenus en évolutions futures afin de sécuriser une livraison stable et testée le 4 janvier 2027. |

---

## B. Suivi quotidien (journal de développement)

> - **Objectif :** remplacer le point quotidien d'équipe par un suivi régulier de l'avancement et des blocages résolus.

| Phase / Sprint | Organisation du travail | Outils utilisés | Difficultés rencontrées et solutions |
| :--- | :--- | :--- | :--- |
| **Phase 1**<br>*(Mars - 19 avril 2026)* | Sessions régulières en soirée et le week-end en parallèle des cours. | GitHub (GitFlow)<br>Wiki GitHub<br>Figma | - Sécurisation de la clé API OpenAI via `python-dotenv` (`.env` exclu de Git).<br>- Absence de SSML sur OpenAI TTS contournée par un module de mixage sur mesure (`pydub` / FFmpeg).<br>- Filtrage des cellules vides (`NaN`) et des furigana japonais via Pandas et expressions régulières. |
| **Phase 2**<br>*(20 avril - 18 oct. 2026)* | Développement itératif par fonctionnalité (interface puis liaison API) et séances de débogage. | GitHub<br>Tableau Kanban<br>Swagger UI (`/docs`) | - Blocage CORS entre Next.js (`:3000`) et FastAPI (`:8000`) réglé via le middleware CORS (TT-004).<br>- Génération longue figeant la page : passage à un traitement asynchrone par `task_id` avec flux **SSE** (`StreamingResponse` / `EventSource`).<br>- Double validation client (`react-dropzone`) et serveur contre les fichiers corrompus ou > 5 Mo (US-205). |
| **Phase 3**<br>*(19 oct. - 21 déc. 2026)* | Travail quasi exclusif sur la reprise du cahier des charges, la modélisation et la rédaction du dossier d'analyse (fin oct. à mi-déc.), puis reprise intensive du code dès le 15 décembre. | Docker Desktop<br>Draw.io<br>Wiki GitHub<br>Word / Clockify | - Erreur `open //./pipe/dockerDesktopLinuxEngine` au premier `docker-compose up -d` (19/10) : démon Docker non lancé et attribut `version` obsolète retiré.<br>- Confusion initiale entre MCD et MLD corrigée en séparant proprement le modèle conceptuel et le schéma relationnel à 10 tables.<br>- Décalage d'un mois sur le développement lié au volume de rédaction de l'analyse, géré par un recalage des phases 3 à 6. |
| **Phase 4**<br>*(22 - 27 déc. 2026)* | *(À compléter : sprint intensif de 6 jours sur le lecteur interactif)* | GitHub Projects<br>PostgreSQL / VS Code | *(À compléter au fil du développement)* |
| **Phase 5**<br>*(28 - 31 déc. 2026)* | *(À compléter : sprint de 4 jours sur les statistiques et l'admin)* | GitHub Projects<br>Swagger UI | *(À compléter au fil du développement)* |
| **Phase 6**<br>*(1er - 4 janv. 2027)* | *(À compléter : sprint final tests, RGPD et déploiement)* | GitHub Actions<br>Pytest / Jest / Playwright | *(À compléter lors de la recette finale)* |

---

## C. Revues et validations

Pour refléter le fonctionnement réel du projet, le suivi est séparé en deux volets : les **démonstrations produit avec la cliente** (qui valident le besoin métier) et le **suivi académique avec les rapporteurs** (qui encadre la méthode, la qualité du dossier et le planning).

### C.1 Démonstrations et validations avec la cliente

| Phase / Date | Ce qui a été présenté ou transmis | Retours de Madame Vroman | Impact sur la suite du projet |
| :--- | :--- | :--- | :--- |
| **Phase 1**<br>*(Avril 2026, maquettes validées le 16/04)* | Maquettes Figma complètes et preuve de concept (PoC) de génération audio. | Temps de transition jugé trop long ; demande d'étiquettes (tags), de mélange des phrases entre leçons, d'aperçu audio avant génération, de choix manuel de la colonne source, d'inversion du sens de révision, d'un compteur d'écoutes, d'une piste SRS et d'un tableau de bord administrateur. | Pivot architectural (**US-303b**) vers un stockage par segments audio individuels pour permettre mélange et inversion sans régénérer l'audio. Enrichissement du backlog pour les Phases 2 à 5. |
| **Phase 2**<br>*(<html><body>
<!--StartFragment--><html><head></head><body>
Title | Assignees | Status | Linked pull requests | Sub-issues progress
-- | -- | -- | -- | --
US-102 (Connexion classique) |   | A faire ce sprint |   |  
US-104 (Déconnexion sécurisée) |   | A faire ce sprint |   |  
US-106 (Gestion des informations du profil) |   | A faire ce sprint |   |  
US-107 (Configuration des préférences globales) |   | A faire ce sprint |   |  
[PIVOT] US-303b (Sauvegarde en Collection Dynamique) |   | A faire ce sprint |   |  
US-501 (Bibliothèque "Mes Médias") |   | A faire ce sprint |   |  
US-502 (Recherche et Tri) |   | A faire ce sprint |   |  
US-507 (Catégorisation par Tags) |   | A faire ce sprint |   |  
TT-002 (Conteneurisation Base de Données) |   | Validé |   |  
US-306 (Indicateur de chargement / UX) |   | Validé |   |  
US-205 (Gestion des erreurs d'importation) |   | Validé |   |  
US-209 (Intégration et Génération du fichier MP3 final) |   | Validé |   |  
US-208 (Interface des Paramètres de Sortie) | Hassan-mumu | Validé |   |  
US-207 (Interface des Paramètres Audio) |   | Validé |   |  
US-204 (Prévisualisation des données) |   | Validé | #106 |  
US-203 (Identification et Mapping des colonnes) |   | Validé |   |  
US-201 (Interface d'importation / Drag & Drop) |   | Validé | #104 |  
TT-006 (architecture-frontend) |   | Validé |   |  
TT-004 (Configuration réseau / CORS) |   | Validé |   |  
US-304 (Édition des Tags MP3) |   | Validé |   |  
US-303 (Assemblage et Exportation Audio) |   | Validé |   |  
US-302 (Gestion dynamique des silences) |   | Validé |   |  
US-301 (Conversion Text-to-Speech) |   | Validé | #87 |  
[Doc] Rédaction de la documentation d'architecture initiale dans le Wiki. |   | En cours |   |  
US-101 (Inscription classique) |   | En cours |   |  
US-206 (Aperçu audio lors de la configuration) |   | Validé | #110 |  
[Setup] Création du dépôt GitHub, du Wiki et configuration du tableau de bord (GitHub Projects) | Hassan-mumu | Validé |   |  
[Setup] Installation et configuration de l'outil de suivi du temps (Toggl/Clockify) pour la traçabilité. | Hassan-mumu | Validé |   |  
[UI/UX] Création des maquettes Figma (Application Oboeru) | Hassan-mumu | Validé |   |  
[Architecture] Définition de l'architecture logicielle (choix du langage, des librairies pour l'audio/vidéo). |   | Validé |   |  
TT-001 (Initialisation des dépôts) | Hassan-mumu | Validé |   |  
TT-003 (Variables d'environnement) |   | Validé |   |  
US-202 (Lecture et extraction automatique / Backend) |   | Validé |   |  
US-401 (Lecteur interactif) |   | Backlog |   |  
[PIVOT] US-302b (Gestion dynamique des silences via Lecteur) |   | Backlog |   |  
US-402 (Chronomètre visuel) |   | Backlog |   |  
US-406 (Mode Aléatoire / Shuffle) |   | Backlog |   |  
US-407 (Inversion du sens de révision) |   | Backlog |   |  
US-404 (Auto-évaluation Vrai/Faux) |   | Backlog |   |  
US-405 (Sauvegarde de la progression) |   | Backlog |   |  
US-403 (Saisie textuelle / Mode Écrit) |   | Backlog |   |  
US-503 (Tableau de bord de progression / Graphique 7 jours) |   | Backlog |   |  
US-505 (Taux de rétention global) |   | Backlog |   |  
US-504 (Analyse Actif vs Passif) |   | Backlog |   |  
US-506 (Suggestions de révision / Consolidation) |   | Backlog |   |  
US-508 (Compteur d'écoutes) |   | Backlog |   |  
US-701 (Dashboard Administrateur) |   | Backlog |   |  
US-702 (Sécurisation de l'espace Admin) |   | Backlog |   |  
TT-005 (Pipeline d'intégration CI/CD) |   | Backlog |   |  
US-103 (Authentification SSO Google) |   | Backlog |   |  
US-105 (Récupération de compte / Mot de passe oublié) |   | Backlog |   |  
US-108 (Gestion de l'abonnement / Type de compte) |   | Backlog |   |  
US-109 (Suppression définitive du compte) |   | Backlog |   |  
US-305 (Génération Vidéo / MP4) |   | Backlog |   |  
US-601 (Importation OCR) |   | Backlog |   |  
US-602 (Importation Anki) |   | Backlog |   |  
US-603 (Génération Audio TMR) |   | Backlog |   |  
US-604 (Connexion Dispositif Sommeil) |   | Backlog |   |  
feat(backend): implémentation du mixeur audio avec Pydub (#51) |   | Validé |   |  
SPIKE-001 (Étude sur la Répétition Espacée - SRS) |   | Backlog |   |  
[Phase 3] TT-006 — Optimisation des performances TTS : parallélisation asynchrone et cache audio mutualisé (SHA-256) | Hassan-mumu | Backlog |   |  
[Évolution] Épic Monétisation — Abonnements Freemium, TTS low-cost et paiement sécurisé Stripe | Hassan-mumu | Backlog |   |  
[US-307] Permettre d'annuler une génération audio en cours pour limiter les coûts API | Hassan-mumu | Backlog |   |  
[US-306b] Transformer le suivi SSE en cadre flottant non bloquant en bas à gauche pour l'apprenant connecté | Hassan-mumu | Backlog |   |  
[US-110] Permettre à l'apprenant de souscrire à un plan payant via Stripe Checkout (Carte / Bancontact) | Hassan-mumu | Backlog |   |  
[US-111] Offrir un portail de facturation et de résiliation autonome (Stripe Customer Portal + lien RGPD) | Hassan-mumu | Backlog |   |  
[US-703] Afficher la comparaison revenus d'abonnements vs coûts OpenAI sur le tableau de bord administrateur | Hassan-mumu | Backlog |   |  

</body></html><!--EndFragment-->
</body>
</html>2026)* | Démonstration du MVP complet : glisser-déposer, gestion d'erreurs, aperçu vocal, suivi temps réel SSE et téléchargement MP3 tagué. | Validation de la fluidité du parcours visiteur et de l'utilité de la progression en direct (SSE). Accord pour passer aux comptes et à la sauvegarde des leçons. | Lancement de la Phase 3 (Docker PostgreSQL et modélisation complète de la base de données). |
| **Phase 3 (point intermédiaire)**<br>*(Fin oct. - 15 déc. 2026)* | *Aucune démonstration produit sur cette période : le travail a porté sur la rédaction du rapport d'analyse, sans nouvelle fonctionnalité visible à montrer.*<br>Transmission du cahier des charges et du backlog (Annexe A) le **15 décembre 2026** pour relecture et signature. | *(En attente du retour et de la signature de Madame Vroman sur le cahier des charges et les US)* | Validation officielle du périmètre fonctionnel avant la reprise intensive du code des Phases 3 et 4. |
| **Fin Phase 3 / Phase 4**<br>*(Planifié : ~27 déc. 2026)* | Démonstration des comptes, de la bibliothèque « Mes médias » et du lecteur interactif (silences à la volée, chronomètre, auto-évaluation). | *(À compléter)* | Ajustements d'ergonomie sur le lecteur et génération de sessions réelles pour alimenter les graphiques de la Phase 5. |
| **Phase 6 (recette finale)**<br>*(Planifié : 4 janvier 2027)* | Recette complète de l'application déployée en ligne. | *(À compléter)* | Validation finale du produit livré avant la défense. |

### C.2 Suivi académique et retours des rapporteurs

| Moment du projet | Interlocuteur | Sujets abordés et éléments présentés | Retours et consignes reçues | Impact sur le rapport et le planning |
| :--- | :--- | :--- | :--- | :--- |
| **Fin Phase 1**<br>*(Avril 2026)* | Rapporteur (**Louis Van Dormael**) | Présentation conjointe (avec la cliente) des maquettes Figma et du PoC audio. | Validation de la direction technique et des ajustements fonctionnels issus de la démonstration. | Intégration du stockage modulaire (`US-303b`) dans le backlog avant le développement du MVP. |
| **Fin Phase 2**<br>*(Octobre 2026)* | Rapporteuse (**Mme Van Den Schrieck**) | Relecture du cahier des charges et présentation du MVP fonctionnel. | Remarques précises sur le dossier : suppression des anglicismes, correction de la casse des titres en français (*« Le chat de gouttière »* et non *« Le Chat De Gouttière »*), manque de détails dans les US (scénarios concrets et validation par la cliente), et planning jugé trop flou (besoin de dates de suivi et d'une planification claire). | Déclenchement de la refonte du cahier des charges et de la rédaction complète du dossier d'analyse, ce qui a décalé d'environ un mois le développement prévu en Phase 3. |
| **En cours de Phase 3**<br>*(Pendant la rédaction, avancement au point 3)* | Rapporteuse (**Mme Van Den Schrieck**) | Point d'étape sur la rédaction du dossier d'analyse (avancé jusqu'à la partie 3 : conception et base de données). Questions posées : comment documenter les changements en cours de développement, faisabilité du projet dans les délais restants et possibilité de recentrer le périmètre en cas de complication. | Consignes claires : privilégier la transparence sur l'utilisation de l'IA, terminer d'abord le dossier d'analyse et établir un planning actualisé et réaliste avant la date finale. | Finalisation complète du rapport d'analyse (Parties 1 à 6 + Annexe B dédiée à la transparence IA et aux liens externes) et recalage du planning de fin décembre avec priorisation des US critiques. |
| **Remise analyse (Phase 3)**<br>*(Mi-décembre 2026)* | Rapporteuse (**Mme Van Den Schrieck**) | Envoi du dossier d'analyse complet (v11) pour discussion prévue le vendredi (priorité sur la partie 3, puis la partie 4 si le temps le permet). | *(À compléter suite à l'entretien)* | Ajustements éventuels sur la conception ou la sécurité avant la fin du développement de la Phase 3. |
| **Fin Phase 5 / Phase 6**<br>*(Planifié : 31 déc. 2026 - 4 janv. 2027)* | Rapporteuse (**Mme Van Den Schrieck**) | Démonstration des tableaux de bord, de l'espace admin RBAC, puis revue finale de l'application déployée et des tests CI/CD. | *(À compléter)* | Stabilisation finale et gel du code avant la finalisation du mémoire. |

---

## D. Rétrospective personnelle (amélioration continue)

> - **Objectif :** prendre du recul sur ma méthode de travail à la fin de chaque phase.

| Phase / Sprint | Gestion du temps (vélocité) | Points positifs (ce que je garde) | Axes d'amélioration (ce que je dois corriger) |
| :--- | :--- | :--- | :--- |
| **Phase 1** | Charge technique légèrement sous-estimée sur `pydub` / FFmpeg et le nettoyage de fichiers variés, mais jalon tenu dans les temps. | Découpage clair par services Python et validation rapide des maquettes Figma avant de coder l'interface. | Lire la documentation officielle plus tôt avant d'intégrer une nouvelle bibliothèque. |
| **Phase 2** | Phase plus longue que prévu suite à l'ajout de 4 US issues des retours clients (US-206 à US-209) et de la gestion SSE, mais résultat fiable. | Structure modulaire Next.js / FastAPI, commits réguliers et choix du SSE qui rend l'interface réactive. | Mieux estimer l'impact sur le calendrier lorsqu'on ajoute des fonctionnalités en cours de route. |
| **Phase 3**<br>*(Point au 15/12)* | Retard d'environ un mois sur le code de la Phase 3, car la reprise du cahier des charges et la rédaction complète de l'analyse ont pris la majorité du temps entre fin octobre et mi-décembre. Il reste 20 jours jusqu'au **4 janvier 2027**. | Dossier d'analyse complet et cohérent, base de données à 10 tables prête dès le départ, Docker fonctionnel et transparence IA posée proprement. | Reprendre immédiatement un rythme de développement quotidien en priorisant strictement le chemin critique (Auth → Bibliothèque → Lecteur dynamique → Stats essentielles → RGPD / Tests) et assumer le report des US secondaires si une complication survient. |
| **Phase 4** | *(À compléter au 27/12/2026)* | *(À compléter)* | *(À compléter)* |
| **Phase 5** | *(À compléter au 31/12/2026)* | *(À compléter)* | *(À compléter)* |
| **Phase 6** | *(À compléter au 04/01/2027)* | *(À compléter)* | *(À compléter)* |