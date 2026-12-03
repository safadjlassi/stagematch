# StageMatch 🎓💼

Application mobile Flutter de recherche de stages, PFE, alternances et premiers emplois en informatique avec **calcul automatique du score de compatibilité (matching)** et **carnet de suivi personnel**.

---

## ✨ Fonctionnalités principales

* **Exploration & Recherche intelligente :** Consultation d'offres réelles via l'API REST Remotive (avec repli Arbeitnow), recherche optimisée (`≥ 2 caractères`) et filtre rapide *« Recommandées ≥ 70 % »*.
* **Matching & Simulation de compétences :** Calcul automatique du pourcentage de correspondance avec le profil de l'étudiant et possibilité de simuler l'ajout d'une compétence manquante en un clic.
* **Candidature externe & Carnet de suivi :** Ouverture de l'annonce officielle dans le navigateur (`url_launcher`) et suivi personnel par étapes (*À postuler* → *CV envoyé* → *Entretien prévu* → *Clôturée*) avec graphique statistique (`fl_chart`).
* **Mode hors connexion :** Sauvegarde locale du profil, des compétences, du carnet de suivi et cache horodaté des dernières offres (`shared_preferences`).

---

## 🏗️ Architecture du projet (Clean Architecture)

```text
lib/
├── core/           # Thème Material 3, constantes et calculateur de matching
├── domain/         # Entités pures et contrats des repositories
├── data/           # Modèles JSON, appels HTTP (Remotive/Arbeitnow) et stockage local
└── presentation/   # Gestion d'état (Cubit/BLoC), écrans et widgets animés