Voici la documentation complète de l'**Epic 7**, rédigée exactement selon ton modèle et ton style, prête à être copiée-collée dans ton Wiki ou ta documentation :

[[⬅️ Retour à la Liste des Epics](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)

---
## **Description et Vision d'affaires**
Cet Epic est dédié à la supervision et à la gestion globale du SaaS. Contrairement aux autres Epics, il est pensé exclusivement pour l'administrateur du système (le créateur de la plateforme) et non pour l'utilisateur final. L'objectif est d'avoir une vue "hélicoptère" sur la santé de l'application : observer les grandes tendances d'utilisation, le volume de comptes créés, ou encore la charge générée par les requêtes audio. Ces métriques globales et anonymisées sont indispensables pour comprendre comment le produit vit réellement, surveiller les coûts d'infrastructure (appels API), anticiper les besoins en serveurs et prendre des décisions stratégiques (basées sur la donnée) pour l'évolution future de la plateforme.


## **Fonctionnalités principales**
* **Tableau de bord global (Dashboard Admin) :** Une interface centrale regroupant les indicateurs clés de performance (KPIs) de l'application sur une période donnée.
* **Suivi des inscriptions et de l'adoption :** Analyse du flux d'utilisateurs (nouveaux comptes, utilisateurs actifs journaliers/mensuels).
* **Métriques d'utilisation du moteur :** Comptabilisation globale du nombre de leçons générées, du format favorisé par les utilisateurs, et du volume d'appels aux API externes (OpenAI).
* **Suivi de la santé du système :** Visualisation des éventuelles erreurs récurrentes globales (ex: échecs lors de l'importation de certains fichiers Excel).


## **Enjeux Techniques et Expérience Utilisateur (UX)**
* **Sécurité et droits d'accès :** Ces données étant sensibles, stratégiques et globales, l'accès à ce tableau de bord doit être strictement verrouillé par un middleware et réservé aux comptes possédant le rôle spécifique d'Administrateur.
* **Performance des requêtes globales :** Agréger les données de l'ensemble des utilisateurs peut être lourd pour la base de données de production. Il faudra optimiser ces requêtes pour ne pas ralentir le backend (et donc l'expérience des apprenants).
* **Lisibilité instantanée (Admin UX) :** L'interface doit permettre à l'administrateur de diagnostiquer l'état et la croissance de l'application en un coup d'œil, grâce à des widgets clairs et des indicateurs de tendance (pourcentages de hausse ou de baisse).


## **Objectifs**
* **Supervision de l'adoption :** L'Administrateur peut voir la courbe d'inscription des nouveaux utilisateurs.
* **Analyse des tendances :** L'application permet d'identifier quelles sont les habitudes globales (durée moyenne des leçons, moments de la journée où le trafic est le plus fort).
* **Anticipation des coûts :** Surveiller le volume d'utilisation de la synthèse vocale pour anticiper la facturation des API externes.
* **Monitoring de la stabilité :** Détecter rapidement si une fonctionnalité spécifique provoque des erreurs chez un grand nombre d'utilisateurs.


## **Liste des User Stories (US)**

* **US-701 (Dashboard Administrateur) :** En tant qu'**Administrateur**, je veux avoir accès à un tableau de bord global listant les tendances d'utilisation (nombre d'inscriptions, leçons les plus générées, volume d'appels API), afin d'analyser la santé, les coûts et l'attractivité de l'application.
* **US-702 (Sécurisation de l'espace Admin) :** En tant qu'**Administrateur**, je veux qu'une barrière de sécurité empêche catégoriquement les utilisateurs normaux d'accéder aux routes et aux données de l'interface d'administration, afin de protéger les données globales du SaaS.

[[⬅️ Retour à la Liste des Epics](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)

---