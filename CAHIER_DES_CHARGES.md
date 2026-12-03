# Cahier des Charges — StageMatch
**Module :** Développement Mobile Flutter (ING2 / S7)  
**Année Universitaire :** 2026–2027  

---

## 1. Présentation générale

| Rubrique | Description |
| :--- | :--- |
| **Contexte** | Les étudiants en cycle ingénieur passent des heures à parcourir des dizaines d'offres de stage, de PFE, d'alternance ou de premier emploi en informatique sans savoir rapidement lesquelles correspondent réellement à leurs compétences techniques, ni comment organiser le suivi personnel de leurs démarches. Le club carrière de l'école souhaite une application mobile permettant à chaque étudiant d'évaluer instantanément sa compatibilité avec des offres réelles et de piloter son carnet de suivi. |
| **Objectif** | Consulter des offres de stage, de PFE, d'alternance et d'emploi en informatique en temps réel, mesurer automatiquement son score de compatibilité (%) selon ses compétences, identifier ses compétences manquantes, accéder à l'annonce originale pour postuler en ligne et organiser son carnet de suivi personnel. |
| **Utilisateur** | Un étudiant en recherche de stage, de PFE, d'alternance ou de premier emploi en informatique, sans compte serveur : son profil (initialisé au premier lancement puis modifiable librement), ses compétences et son carnet de suivi d'offres sont enregistrés localement sur le téléphone. |
| **Source de données** | API publique **Remotive** (gratuite et sans clé) : <br>• Liste des offres : `https://remotive.com/api/remote-jobs?category=software-dev` <br>• Recherche par mot-clé : `https://remotive.com/api/remote-jobs?search=<mot_cle>` <br>• Repli possible sur l'API **Arbeitnow** : `https://www.arbeitnow.com/api/job-board-api` |

---

## 2. Écrans de l'application

* **Offres (Accueil) :** En-tête rétractable (`SliverAppBar`), barre de recherche par mot-clé, filtre rapide *« Recommandées ≥ 70 % »* (`FilterChip`), actualisation par glissement (`RefreshIndicator`) et liste d'offres avec badge de score de compatibilité (%).
* **Détail d'une offre :** Transition `Hero` sur le logo/titre, jauge circulaire animée du score de compatibilité, liste des compétences possédées vs manquantes (avec simulation d'ajout en un clic), bouton *« Voir l'annonce originale »* (`url_launcher`) pour postuler en ligne et bouton *« Ajouter à mon suivi »*.
* **Mon carnet de suivi :** Graphique récapitulatif des offres suivies (`fl_chart`), filtre par étape personnelle (`SegmentedButton` : *Toutes, À postuler, CV envoyé, Entretien prévu, Clôturée*) et suppression par glissement (`Dismissible`).
* **Mon profil :** Informations personnelles et académiques (nom, filière, niveau d'études), gestion des compétences techniques et linguistiques via badges interactifs (`AnimatedContainer`), et choix du thème (clair / sombre).

---

## 3. Besoins fonctionnels

1. Afficher la liste des offres de stage, de PFE, d'alternance et d'emploi en informatique récupérées depuis l'API REST avec le titre, l'entreprise, le type de contrat et le score de compatibilité calculé automatiquement.
2. Rechercher des offres par mot-clé (ex. `Flutter`, `C#`, `Python`, `React`) et filtrer les offres dont le score de compatibilité est supérieur ou égal à 70 %.
3. Consulter le détail d'une offre : description complète, jauge circulaire animée de compatibilité, compétences requises possédées et compétences manquantes.
4. Gérer son profil étudiant (nom, prénom, filière, niveau d'études) ainsi que ses compétences techniques et linguistiques (ajout et suppression par badges cliquables animés).
5. Simuler ou ajouter en un clic une compétence manquante directement depuis la fiche d'une offre pour observer l'évolution immédiate du score de matching.
6. Ouvrir le lien original de l'offre dans le navigateur externe (`url_launcher`) pour déposer sa candidature en ligne et sauvegarder l'offre dans son carnet de suivi personnel avec l'étape initiale *« À postuler »*.
7. Consulter son carnet de suivi, mettre à jour l'avancement personnel de chaque offre (*À postuler*, *CV envoyé*, *Entretien prévu*, *Clôturée*), supprimer par glissement (`Dismissible`) et visualiser un graphique récapitulatif.
8. Conserver le profil, les compétences, le carnet de suivi et un cache local des dernières offres après fermeture de l'application (`shared_preferences`).

---

## 4. Règles de gestion

* **Formule du score de compatibilité :**  
  $$\text{Score (\%)} = \left( \frac{\text{Nombre de compétences requises possédées}}{\text{Nombre total de compétences requises}} \right) \times 100$$
* **Données insuffisantes :** Si une offre récupérée depuis l'API ne précise aucune compétence requise (liste de tags vide), le score n'est pas calculé et l'application affiche *« Données insuffisantes »*.
* **Unicité dans le carnet de suivi :** Une même offre ne peut être ajoutée qu'une seule fois au carnet de suivi ; une fois enregistrée, le bouton *« Ajouter à mon suivi »* devient *« Déjà dans mon suivi »*.
* **Optimisation des appels réseau :** Une recherche de moins de 2 caractères ne déclenche pas d'appel HTTP vers l'API distante.
* **Mode hors connexion (Cache) :** En l'absence de connexion Internet, l'application affiche les dernières offres mises en cache localement accompagnées de la date et de l'heure de dernière synchronisation.

---

## 5. Fonctionnalités Bonus

* Tableau de bord statistique des offres suivies par étape et score moyen sous forme de graphique (`fl_chart`).
* Ouverture directe de l'offre officielle en ligne (`url_launcher`).
* Partage d'une offre ou export du carnet de suivi (`share_plus`).
* Publication / génération d'un package installable (`APK` release).

---

## 6. Maquette (Croquis)

*(Placer l'image `docs/maquettes_stagematch.png` dans le dépôt)*  
![Maquettes StageMatch](docs/maquettes_stagematch.png)