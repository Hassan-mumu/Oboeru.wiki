# 8. Architecture / Schémas

> #### A. Schémas (réseau, électronique, DB, UML, …)
> #### B. Structure de l’application
> #### C. Conception de la DB
> #### D. Présentation de l’API (+ lien documentation)
> #### E. Fonctionnements intéressants
> #### F. Configurations
> #### G. Documents utiles

## A. Schémas techniques

## B. Structure de l'application

## C. Conception de la DB

La persistance des données d'Oboeru repose sur un système de gestion de base de données relationnelle (SGBDR) **PostgreSQL 15**, conteneurisé via **Docker** pour garantir l'isolation et la reproductibilité de l'environnement (TT-002). L'interfaçage avec le backend **FastAPI** est assuré par l'ORM **SQLAlchemy**.

### Normes et conventions 

#### 1. Conventions de nommage
* **Casse :** Utilisation stricte du `snake_case` (minuscules séparées par des tirets bas) pour éviter les problèmes de sensibilité à la casse sous PostgreSQL.
* **Tables :** Nommées au pluriel (`utilisateurs`, `lecons`, `mots`, `tags`, `revisions`, `progressions`) à l'exception des concepts indénombrables (`sommeil`).
* **Clés Primaires (PK) :** Préfixées par le nom de l'entité au singulier suivi de `_id` (ex: `user_id`, `lecon_id`, `mot_id`).
* **Clés Étrangères (FK) :** Conservent exactement le nom de la clé primaire qu'elles référencent afin de faciliter la lecture des jointures.
* **Tables de jonction (N:M) :** Nommées par la concaténation des deux entités liées (`lecon_tags`, `mot_tags`).

#### 2. Choix des types de données
* **Identifiants (`UUID v4`) :** Toutes les clés primaires utilisent le type natif `UUID` de PostgreSQL au lieu d'entiers auto-incrémentés (`SERIAL`), empêchant l'énumération prédictive des ressources dans les URL de l'API.
* **Données semi-structurées (`JSON`) :** Utilisé pour les préférences utilisateurs et les paramètres de génération (`parametre_audio`, `parametre_sortie`, `donnees_dispositif`), offrant une flexibilité d'évolution sans migrations lourdes.
* **Horodatage (`DateTime`) :** Toutes les dates sont stockées en temps universel coordonné (`UTC`).

#### 3. Politiques de sécurité et conformité RGPD

* **Mots de passe :** Aucun mot de passe n'est stocké en clair ; seule l'empreinte hachée via **Bcrypt** est conservée dans `mot_de_passe`.
* **Droit à l'oubli (US-109) :** Toutes les relations dépendant de la table `utilisateurs` appliquent la contrainte `ON DELETE CASCADE`. La suppression d'un compte entraîne la purge automatique et immédiate de ses leçons, mots, tags, sessions, révisions et données de sommeil.
* **Contrôle d'accès (US-702) :** La colonne `role` (`apprenant` vs `admin`) verrouille l'accès aux routes analytiques globales du SaaS.

---

### Dictionnaire de données 

#### Table `utilisateurs`

Stocke les comptes, les informations d'authentification (classique et Google SSO) et les préférences par défaut.

| Colonne | Type SQL | Contraintes | Défaut | Rôle métier & US |
| :--- | :--- | :--- | :--- | :--- |
| `user_id` | UUID | PK, NOT NULL | `uuid4()` | Identifiant unique du compte |
| `email` | VARCHAR | UNIQUE, INDEX, NOT NULL | - | Adresse de connexion (US-101, US-102) |
| `mot_de_passe` | VARCHAR | NULLABLE | `NULL` | Hash Bcrypt (Null si SSO - US-101) |
| `nom_complet` | VARCHAR | NULLABLE | `NULL` | Nom affiché sur le profil (US-106) |
| `role` | VARCHAR | NOT NULL | `'apprenant'` | Droits : `apprenant` ou `admin` (US-702) |
| `sso` | VARCHAR | NULLABLE | `NULL` | Identifiant tiers Google (US-103) |
| `plan_abonnement` | VARCHAR | NOT NULL | `'gratuit'` | Type de forfait actif (US-108) |
| `preference_globale` | JSON | NOT NULL | `'{}'` | Réglages audio par défaut (US-107) |
| `token_reinitialisation` | VARCHAR | NULLABLE | `NULL` | Jeton de récupération (US-105) |
| `token_expiration` | TIMESTAMP | NULLABLE | `NULL` | Date limite du jeton (US-105) |
| `date_creation` | TIMESTAMP | NOT NULL | `NOW()` | Date d'inscription (US-701) |
| `date_mise_a_jour` | TIMESTAMP | NOT NULL | `NOW()` | Dernière modification du profil |

#### Table `lecons`

Représente un projet généré par un apprenant, ses paramètres figés et ses statistiques d'écoute.

| Colonne | Type SQL | Contraintes | Défaut | Rôle métier & US |
| :--- | :--- | :--- | :--- | :--- |
| `lecon_id` | UUID | PK, NOT NULL | `uuid4()` | Identifiant unique de la leçon |
| `user_id` | UUID | FK (`utilisateurs`), CASCADE | - | Propriétaire de la leçon |
| `titre` | VARCHAR | NOT NULL | - | Titre de la leçon et tag ID3 (US-304) |
| `format` | VARCHAR | NOT NULL | `'mp3'` | Format : `mp3`, `mp4`, `dynamique` (US-305) |
| `source` | VARCHAR | NOT NULL | `'excel'` | Origine : `excel`, `ocr`, `anki` (US-601, 602) |
| `ecoutes` | INTEGER | NOT NULL | `0` | Compteur d'écoutes complètes (US-508) |
| `parametre_audio` | JSON | NOT NULL | - | Voix, vitesse, volume, silence (US-207) |
| `parametre_sortie` | JSON | NOT NULL | - | Options de traduction et d'export (US-208) |
| `chemin_fichier_statique` | VARCHAR | NULLABLE | `NULL` | Chemin serveur du MP3/MP4 complet (US-209) |
| `date_creation` | TIMESTAMP | NOT NULL | `NOW()` | Date pour tri bibliothèque (US-501, 502) |
| `date_mise_a_jour` | TIMESTAMP | NOT NULL | `NOW()` | Date de dernière modification |

#### Table `mots`

Contient les paires de vocabulaire extraites et les chemins vers les segments audios individuels.

| Colonne | Type SQL | Contraintes | Défaut | Rôle métier & US |
| :--- | :--- | :--- | :--- | :--- |
| `mot_id` | UUID | PK, NOT NULL | `uuid4()` | Identifiant unique du mot |
| `lecon_id` | UUID | FK (`lecons`), CASCADE | - | Leçon parente |
| `mot_source` | VARCHAR | NOT NULL | - | Terme en langue source (US-202, 203) |
| `mot_traduction` | VARCHAR | NULLABLE | `NULL` | Terme traduit (US-202, 203) |
| `position` | INTEGER | NOT NULL | - | Ordre initial avant mode aléatoire (US-406) |
| `chemin_audio_source` | VARCHAR | NULLABLE | `NULL` | Audio individuel source (US-303b, 302b) |
| `chemin_audio_traduction` | VARCHAR | NULLABLE | `NULL` | Audio individuel traduit (US-303b, 302b) |

#### Tables de catégorisation : `tags`, `lecon_tags`, `mot_tags`

Permettent l'organisation thématique transversale des leçons et du vocabulaire (US-507).

| Table / Colonne | Type SQL | Contraintes | Défaut | Rôle métier & US |
| :--- | :--- | :--- | :--- | :--- |
| `tags.tag_id` | UUID | PK, NOT NULL | `uuid4()` | Identifiant du tag |
| `tags.utilisateur_id` | UUID | FK (`utilisateurs`), CASCADE | - | Créateur du tag |
| `tags.nom` | VARCHAR | NOT NULL | - | Libellé de l'étiquette (US-507) |
| `tags.couleur` | VARCHAR | NOT NULL | `'#2a5b45'` | Code hexadécimal d'affichage |
| `lecon_tags.lecon_id` | UUID | PK, FK (`lecons`), CASCADE | - | Liaison N:M Leçon ↔ Tag |
| `lecon_tags.tag_id` | UUID | PK, FK (`tags`), CASCADE | - | Liaison N:M Leçon ↔ Tag |
| `mot_tags.mot_id` | UUID | PK, FK (`mots`), CASCADE | - | Liaison N:M Mot ↔ Tag |
| `mot_tags.tag_id` | UUID | PK, FK (`tags`), CASCADE | - | Liaison N:M Mot ↔ Tag |

#### Table `sessions_apprentissage`

Enregistre chaque session d'écoute ou d'entraînement pour calculer le temps d'étude actif vs passif.

| Colonne | Type SQL | Contraintes | Défaut | Rôle métier & US |
| :--- | :--- | :--- | :--- | :--- |
| `study_id` | UUID | PK, NOT NULL | `uuid4()` | Identifiant de la session |
| `user_id` | UUID | FK (`utilisateurs`), CASCADE | - | Apprenant concerné |
| `lecon_id` | UUID | FK (`lecons`), CASCADE | - | Leçon étudiée |
| `mode` | VARCHAR | NOT NULL | - | `actif`, `passif`, `ecrit`, `tmr` (US-504, 603) |
| `sens_revision` | VARCHAR | NOT NULL | `'source_vers_trad'` | Sens d'écoute choisi (US-407) |
| `date_debut` | TIMESTAMP | NOT NULL | `NOW()` | Début de la session (US-503) |
| `date_fin` | TIMESTAMP | NULLABLE | `NULL` | Fin de session pour calcul durée (US-504) |

#### Table `revisions`

Journal granulaire de chaque réponse donnée par l'apprenant lors d'une session active ou écrite.

| Colonne | Type SQL | Contraintes | Défaut | Rôle métier & US |
| :--- | :--- | :--- | :--- | :--- |
| `revision_id` | UUID | PK, NOT NULL | `uuid4()` | Identifiant de l'évaluation |
| `session_id` | UUID | FK (`sessions_apprentissage`) | - | Session parente |
| `mot_id` | UUID | FK (`mots`), CASCADE | - | Mot évalué |
| `correct` | BOOLEAN | NOT NULL | - | Auto-évaluation Vrai/Faux (US-404, 505) |
| `texte_saisi` | VARCHAR | NULLABLE | `NULL` | Réponse tapée en mode écrit (US-403) |
| `date_revision` | TIMESTAMP | NOT NULL | `NOW()` | Horodatage de la réponse (US-405) |

####  Table `progressions`

Stocke les métriques d'apprentissage par répétition espacée (SRS) propres à chaque couple Utilisateur-Mot.

| Colonne | Type SQL | Contraintes | Défaut | Rôle métier & US |
| :--- | :--- | :--- | :--- | :--- |
| `progression_id` | UUID | PK, NOT NULL | `uuid4()` | Identifiant de suivi SRS |
| `user_id` | UUID | FK (`utilisateurs`), CASCADE | - | Apprenant concerné |
| `mot_id` | UUID | FK (`mots`), CASCADE | - | Mot suivi |
| `pourcentage` | FLOAT | NOT NULL | `2.5` | Facteur de facilité / maîtrise (SPIKE-001) |
| `intervalle_jours` | INTEGER | NOT NULL | `1` | Écart en jours avant prochaine révision |
| `repetitions` | INTEGER | NOT NULL | `0` | Nombre de réussites consécutives |
| `prochaine_revision` | TIMESTAMP | NOT NULL | `NOW()` | Date cible de révision (US-506) |

#### Table `sommeil`

Centralise les données nocturnes issues des capteurs externes pour analyser leur impact sur la rétention.

| Colonne | Type SQL | Contraintes | Défaut | Rôle métier & US |
| :--- | :--- | :--- | :--- | :--- |
| `sommeil_id` | UUID | PK, NOT NULL | `uuid4()` | Identifiant du relevé |
| `user_id` | UUID | FK (`utilisateurs`), CASCADE | - | Apprenant concerné |
| `date_nuit` | DATE | NOT NULL | - | Date de la nuit analysée (US-604) |
| `donnees_dispositif` | JSON | NULLABLE | `NULL` | Payload brut du tracker externe (US-604) |

### Journal des modifications

| Version | Date | Auteur | Modifications apportées | Raison / Impact (US) |
| :--- | :--- | :--- | :--- | :--- |
| **v0.0** | Phase 3 | Équipe Oboeru | Création initiale des 10 tables sous PostgreSQL 15 (Docker). | Mise en place du socle de persistance (TT-002). |
| **v0.0** | Phase 3 | Équipe Oboeru | Ajout de `chemin_audio_source` et `chemin_audio_traduction` dans `mots`. | Pivot architectural vers une collection dynamique pour le lecteur interactif (US-303b, US-302b). |

## D. Présentation de l'API

## E. Fonctionnements intéressants

## F. Configurations

## H. Documents utiles
