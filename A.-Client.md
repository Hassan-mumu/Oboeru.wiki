# 1. Client

## Description du client

### **Nom du client :**
 Vroman Marie-Noël 

### **Description du client :** 
 Madame Vroman est une enseignante de la Haute Ecole Ephec , elle y enseigne différents cours dans le domaine de l'informatique. Professionnel en Java, réseau et en administration réseau, elle à su prouver son expertise durant ses nombreuse années de services au sein de l'Ephec.

### Objectifs

Les objectifs techniques de ce projet sont de concevoir une application qui automatisera le traitement de données textuelles pour générer des supports médias. Plus précisément, l'application devra :

- Automatiser la création : Remplacer le traitement manuel actuel (copier-coller Excel, Google Traduction TTS, montage Audacity) en prenant en entrée des fichiers textes ou Excel pour générer automatiquement l'audio ou la vidéo finale.

- Offrir des paramètres de personnalisation avancés : L'utilisateur doit pouvoir définir l'ordre de lecture (langue cible ou traduction en premier), ajouter et régler la durée des silences entre les phrases ou les langues, et cibler les informations utiles en filtrant le "bruit" (données inutiles).

- Générer 3 types de supports :

  - Audio "Voiture" : Des fichiers (ex: MP3) avec mise à jour automatique des balises (Tags MP3) pour un affichage correct sur l'écran des autoradios.

  - Audio "Nuit" (TMR) : Des supports dédiés au sommeil incluant une musique de fond ou des sons neutres, liés à un audio d'apprentissage écouté le jour (concept de réactivation ciblée de la mémoire).

  - Vidéo : Des vidéos où les phrases s'affichent à l'écran en synchronisation avec la bande sonore, avec la possibilité de paramétrer l'affichage (ex: avec ou sans furigana pour le japonais).

- Intégrer une dimension analytique (R&D) : Créer des statistiques en analysant le sommeil de l'utilisateur (via un dispositif à concevoir), la mémorisation post-sommeil, et l'utilisation des audios générés.

- Prévoir une évolutivité : Trouver une solution pour traiter les phrases multilingues, intégrer potentiellement la reconnaissance d'images (pour scanner des livres), et explorer l'import depuis d'autres sources comme Anki.

### Finalité

La finalité de ce projet est de fournir un outil d'aide à l'apprentissage de nouvelles matières, ainsi qu'à la consolidation et la réactivation de connaissances acquises.

- Il s'agit d'optimiser le temps des apprenants, notamment pour les personnes effectuant de nombreux déplacements (apprentissage au volant) ou en exploitant les phases de sommeil.

- Contrairement aux contenus standardisés que l'on trouve en ligne (ex: "apprendre l'anglais en dormant" sur YouTube), la finalité est d'obtenir des supports d'étude entièrement personnalisés, collant parfaitement aux connaissances spécifiques et aux besoins de l'utilisateur.

- Bien que le projet s'applique initialement à l'apprentissage des langues (japonais, anglais), la finalité à long terme est qu'il soit utilisable pour tout type de matière (anatomie, géographie, statistiques, etc.).

## Réunions avec le client

| Date       | Sujet de la réunion | Démo présentée | Avis du client | Suggestions du client | Avis négatifs / Points à améliorer | Autres remarques |
|------------|---------------------|----------------|----------------|-----------------------|------------------------------------|------------------|
| 01/04/2026 | Présentation du sujet de TFE et acquisition du cahier des charges | Proposition théorique de la plateforme web | N/A | N/A | N/A | Compréhension de la problématique avec Mme Vroman. |
| 16/04/2026 | Présentation de l'interface et du design | Maquette complète réalisée sur Figma | Positif | - Ajouter un aperçu audio de la voix<br>- Permettre l'inversion du sens de traduction | N/A | N/A |
| 16/10/2026 | Présentation des fonctionnalités développées | MVP (Minimum Viable Product) | Très positif (cliente satisfaite, expérience fluide et fonctionnelle) | N/A | Aucun (rien à redire) | N/A |