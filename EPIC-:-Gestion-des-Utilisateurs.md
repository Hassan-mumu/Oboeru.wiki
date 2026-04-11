[⬅️ Retour à la Liste des Epics](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)

---

### EPIC 1 : Gestion du Compte et des Préférences Utilisateur

## **Description et Vision d'affaires**
Cette épic constitue la fondation de l'application SaaS Oboeru. Elle gère le cycle de vie complet des comptes et garantit un accès sécurisé à l'espace de travail personnel. L'application reposant sur la génération de médias personnalisés et le suivi statistique sur le long terme (Active Recall), il est impératif d'isoler les données. Le processus commence lorsqu'un **Utilisateur Visiteur** crée son compte pour devenir un **Apprenant Connecté**, générant ainsi sa "maison" virtuelle où seront stockés ses fichiers Excel importés, ses médias audios/vidéos générés et son historique d'apprentissage. Cet Epic garantit que chaque **Apprenant Connecté** retrouve son tableau de bord et sa progression, peu importe l'ordinateur depuis lequel il se connecte. La gestion du profil s'étend également à la centralisation des préférences de génération globales (voix, durée des silences), permettant au système d'automatiser et d'accélérer les futures créations de leçons.

## **Fonctionnalités principales**
* **Création et authentification sécurisée :** Inscription classique ou via Google (SSO), sécurisation des sessions (JWT) et protection des données de connexion.
* **Gestion du profil et des préférences globales :** Espace centralisé permettant à l'utilisateur de modifier ses informations personnelles et de définir ses réglages audio par défaut (type de voix, vitesse de lecture, temps de silence) pour ses futures sessions.
* **Administration du cycle de vie du compte :** Processus de récupération de mot de passe, consultation du plan d'abonnement et application du droit à l'oubli (RGPD) avec la suppression des données.

## **Enjeux Techniques et Expérience Utilisateur (UX)**
* **Friction minimale :** Le processus d'intégration (Onboarding) doit être le plus rapide possible pour ne pas décourager l'**Utilisateur Visiteur**. L'implémentation d'une connexion "Single Sign-On" (SSO) via Google est un point clé pour répondre à ce besoin.
* **Sécurité des données :** Cet Epic porte la responsabilité de la protection des données personnelles (mots de passe hachés, sécurisation des sessions via des tokens JWT - JSON Web Tokens).
* **Personnalisation :** Les réglages par défaut de l'**Apprenant Connecté** (type de voix, volume, vitesse de lecture) permettront de pré-remplir automatiquement la page "Configuration" pour lui faire gagner du temps à chaque création de support.
* **Conformité :** L'Epic prévoit les règles de base du RGPD (Règlement Général sur la Protection des Données), notamment le droit à l'oubli.

## **Objectifs**
* **Inscription classique :** Un **Utilisateur Visiteur** peut créer un compte de manière sécurisée en utilisant une adresse e-mail et un mot de passe.
* **Authentification SSO (Google) :** Un **Utilisateur Visiteur** peut s'inscrire ou un **Apprenant Connecté** peut se connecter en un clic via son compte Google pour réduire la friction à l'entrée.
* **Connexion/Déconnexion :** Tout **Apprenant Connecté** peut se connecter à son espace de travail et s'en déconnecter de manière sécurisée, protégeant ainsi ses données sur des appareils partagés.
* **Réinitialisation de mot de passe :** Un **Apprenant Connecté** (ayant perdu son accès) peut demander et effectuer une réinitialisation sécurisée via un lien envoyé par e-mail.
* **Édition du profil utilisateur :** Chaque **Apprenant Connecté** peut modifier ses informations personnelles de base (Nom complet, adresse e-mail).
* **Configuration des préférences globales :** L'**Apprenant Connecté** peut définir et sauvegarder ses paramètres de génération favoris (Type de voix, Volume, Vitesse de lecture, Durée des silences) afin qu'ils soient pré-remplis lors de la création d'un nouveau projet.
* **Consultation de l'abonnement :** L'**Apprenant Connecté** peut visualiser directement depuis son profil son type de compte actuel (ex: Plan Étudiant).
* **Suppression du compte (Droit à l'oubli) :** Un **Apprenant Connecté** peut demander la suppression définitive de son compte, ce qui entraîne l'effacement de toutes ses données personnelles, médias et statistiques associés.

## **Liste des User Stories (US)**
* **US-101 (Inscription classique) :** En tant qu'**Utilisateur Visiteur**, je veux pouvoir créer un compte avec mon adresse e-mail et un mot de passe sécurisé afin d'accéder à l'application et sauvegarder mes futures données.
* **US-102 (Connexion classique) :** En tant qu'**Apprenant Connecté**, je veux pouvoir me connecter avec mon e-mail et mon mot de passe afin de retrouver mon espace personnel.
* **US-103 (Authentification SSO) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux pouvoir m'inscrire ou me connecter en un clic via mon compte Google afin de gagner du temps.
* **US-104 (Déconnexion sécurisée) :** En tant qu'**Apprenant Connecté**, je veux pouvoir me déconnecter de ma session afin de protéger mes données si j'utilise un ordinateur public.
* **US-105 (Récupération de compte) :** En tant qu'**Apprenant Connecté** ayant oublié mon mot de passe, je veux pouvoir recevoir un lien sécurisé par e-mail afin de le réinitialiser.
* **US-106 (Gestion des informations du profil) :** En tant qu'**Apprenant Connecté**, je veux pouvoir consulter et modifier mes informations personnelles (Nom complet, e-mail) depuis ma page profil afin de les maintenir à jour.
* **US-107 (Configuration des préférences globales) :** En tant qu'**Apprenant Connecté**, je veux pouvoir définir mes réglages de génération par défaut dans mon profil afin qu'ils soient appliqués automatiquement à mes futurs projets.
* **US-108 (Gestion de l'abonnement / Type de compte) :** En tant qu'**Apprenant Connecté**, je veux pouvoir visualiser mon type de plan actuel (ex: Plan Étudiant) depuis mon profil.
* **US-109 (Suppression définitive du compte) :** En tant qu'**Apprenant Connecté**, je veux pouvoir supprimer définitivement mon compte et toutes les données et médias qui y sont associés afin de protéger ma vie privée.

[⬅️ Retour à la Liste des Epics](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)

---