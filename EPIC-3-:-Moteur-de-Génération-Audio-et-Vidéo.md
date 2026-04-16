[⬅️ Retour à la Liste des Epics](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)

---
## **Description et Vision d'affaires**
Cette épic constitue le cœur technologique de l'application Oboeru. C'est ici que la magie opère : elle transforme les données brutes extraites (lors de l'Epic 2) en véritables supports d'apprentissage consommables (fichiers audio et vidéo). Cet Epic rassemble toute la logique métier complexe du traitement multimédia. Il est chargé de communiquer avec des services de synthèse vocale (Text-to-Speech), d'assembler intelligemment les différentes pistes avec une précision temporelle, et de formater le rendu final. C'est ce moteur qui permet de répondre au besoin fondamental de l'étudiant (qu'il soit visiteur d'un jour ou inscrit sur le long terme) : générer automatiquement des leçons écoutables en voiture, en marchant ou pendant le sommeil, en remplaçant un processus de montage manuel jusqu'ici long et fastidieux.


## **Fonctionnalités principales**
* **Synthèse Vocale (Text-to-Speech) :** Connexion aux API externes (ex: Google Cloud TTS ou OpenAI) pour transformer le texte (Japonais/Français) en pistes audios de haute qualité.
* **Montage Audio Automatisé :** Assemblage des pistes vocales et insertion dynamique de silences paramétrables entre la langue source et la langue cible, simulant ainsi le délai de réflexion nécessaire à la révision.
* **Formatage et Métadonnées :** Édition des Tags MP3 (ID3 tags) pour inclure le nom de la leçon, garantissant un affichage propre sur les écrans externes (autoradios, lecteurs mobiles).
* **Génération Vidéo (Optionnelle) :** Création d'un fichier MP4 synchronisant la piste audio générée avec l'affichage textuel des phrases à l'écran, idéal pour l'apprentissage combiné (visuel et auditif).



## **Enjeux Techniques et Expérience Utilisateur (UX)**
* **Orientation Utilisateur :** La génération doit s'adapter au profil. Un Visiteur doit pouvoir télécharger directement son fichier, tandis qu'un Apprenant Connecté s'attend à ce qu'il soit aussi sauvegardé dans son compte.
* **Performance et Asynchronisme :** La génération multimédia est "lourde". Le backend doit traiter ces calculs sans bloquer l'interface, et le frontend doit rassurer l'utilisateur via des barres de progression.
* **Précision du timing :** Les silences insérés doivent respecter à la milliseconde près les réglages définis par l'utilisateur pour ne pas frustrer son rythme de réflexion (Active Recall).
* **Lisibilité nomade (UX "hors ligne") :** Les métadonnées MP3 sont cruciales pour que l'étudiant sache exactement quelle leçon est en cours de lecture une fois dans sa voiture.


## **Objectifs**
* **Génération vocale :** Convertir chaque phrase extraite en fichier audio via l'API TTS.
* **Insertion des silences :** Lire les préférences de l'utilisateur et générer un segment audio de silence (ex: 5 secondes) à insérer entre les langues.
* **Concaténation MP3 :** Coller toutes les pistes et silences bout à bout pour créer une piste unique et fluide au format `.mp3`.
* **Édition des métadonnées :** Injecter le titre du projet dans les propriétés du fichier MP3 généré.
* **Génération Vidéo :** Créer une vidéo MP4 où le texte lu apparaît à l'écran de manière synchronisée avec l'audio (si l'option est choisie).
* **Retour utilisateur :** Afficher l'état d'avancement de la génération sur l'interface.


## **Liste des User Stories (US)**

* **US-301 (Conversion Text-to-Speech) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux que mes textes importés soient convertis en voix naturelles via une API, afin d'obtenir un support de prononciation de haute qualité.
* **US-302 (Gestion dynamique des silences) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux pouvoir définir la durée des silences (en secondes) insérés entre les mots, afin d'avoir suffisamment de temps pour réfléchir à la traduction pendant que je conduis.
* **US-302*b* (Gestion dynamique des silences) :** *Modification :* Au lieu que le silence soit "cuit" dans le fichier MP3 final par le backend, c'est le lecteur audio du Frontend qui gérera cette pause (avec un simple `setTimeout` en JavaScript).
* **US-303 (Assemblage et Exportation Audio) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux obtenir un fichier MP3 unique qui compile toutes mes phrases et mes silences, afin de pouvoir l'écouter en continu.
* **US-303*b* (Assemblage et Exportation Audio) :** *Modification majeure :* Cette US doit être transformée. Ce n'est plus "obtenir un fichier MP3 unique", mais "sauvegarder la collection d'audios dans une base de données pour permettre une lecture dynamique". *(On pourra garder une option d'exportation MP3 classique plus tard si la cliente veut écouter hors ligne sur une clé USB).*
* **US-304 (Édition des Tags MP3) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux que le fichier généré contienne les bonnes métadonnées (titre de la leçon), afin qu'il s'affiche correctement sur l'écran de mon autoradio ou de mon téléphone.
* **US-305 (Génération Vidéo / MP4) :** En tant qu'**Apprenant Connecté**, je veux pouvoir opter pour la génération d'une vidéo synchronisée avec le texte, afin de stimuler ma mémoire visuelle en plus de mon écoute.
* **US-306 (Indicateur de chargement / UX) :** En tant qu'**Utilisateur Visiteur** ou **Apprenant Connecté**, je veux voir une barre de progression pendant la création de mon fichier, afin d'être rassuré sur le fait que l'application traite ma demande.

[⬅️ Retour à la Liste des Epics](https://github.com/Hassan-mumu/Oboeru/wiki/C.-Liste-des-Epics)

---