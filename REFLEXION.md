# Journal de Réflexion et Choix d'Architecture — StageMatch

Ce document trace nos décisions de conception, l'évolution du besoin métier et les choix techniques adoptés tout au long du développement de **StageMatch**.

---

## 1. Évolution de la logique métier : du « Suivi de candidature » au « Carnet de suivi personnel »

- **Problématique initiale :** Les APIs publiques d'offres d'emploi (Remotive, Arbeitnow) fonctionnent uniquement en lecture seule (`GET`). Elles ne disposent pas d'espace recruteur ni de serveur backend permettant d'envoyer un CV directement ou de recevoir une réponse automatique d'acceptation/refus.
- **Décision retenue :** Plutôt que de simuler une fausse soumission serveur, nous avons conçu l'application comme un **assistant personnel de matching et d'organisation** fidèle à l'usage réel d'un étudiant :
  1. L'étudiant évalue sa compatibilité dans **StageMatch**.
  2. Il ouvre la vraie page de l'entreprise via `url_launcher` (*« Voir l'annonce originale »*) pour déposer son CV en ligne.
  3. Il pilote lui-même l'avancement de ses démarches dans son carnet local (*À postuler* → *CV envoyé* → *Entretien prévu* → *Clôturée*).

---

## 2. Choix techniques et justification

| Aspect | Choix retenu | Justification |
| :--- | :--- | :--- |
| **Architecture** | **Clean Architecture (3 couches)** (`domain`, `data`, `presentation`) | Permet d'isoler la logique métier (calcul du score de matching, règles de gestion) des appels API et de l'interface Flutter, facilitant les tests unitaires et la maintenance. |
| **Gestion d'état** | **BLoC / Cubit (`flutter_bloc`)** | Offre une séparation claire entre les états de chargement (`Loading`, `Loaded`, `OfflineCache`, `Error`) et les widgets UI, tout en étant facilement testable avec `bloc_test`. |
| **Source de données** | **API Remotive + Repli Arbeitnow** | API REST gratuite sans clé d'authentification exposant les `tags` techniques nécessaires au calcul du score de compatibilité. |
| **Persistance & Cache** | **`shared_preferences`** | Léger, rapide et multiplateforme pour stocker le profil étudiant, la liste des compétences, le carnet de suivi sérialisé en JSON et le cache hors-ligne. |
| **Expérience Utilisateur** | **Material 3 + Widgets animés** | Utilisation de `SliverAppBar`, `FilterChip`, `Hero`, `AnimationController` (jauge circulaire), `SegmentedButton`, `Dismissible` et `fl_chart` pour une interface fluide et moderne. |

---

## 3. Gestion des cas limites (Edge Cases)

- **Offres sans tags de compétences :** Certaines offres de l'API retournent une liste `tags` vide. Pour éviter une division par zéro ou un score trompeur de `0 %`, le calculateur renvoie `null` et l'interface affiche *« Données insuffisantes »*.
- **Optimisation réseau :** Blocage des requêtes HTTP lorsque la saisie utilisateur contient moins de 2 caractères afin d'éviter de saturer l'API publique.
- **Continuité hors-ligne :** Sauvegarde automatique de la dernière réponse valide avec horodatage (`DateTime`) pour garantir l'affichage des offres même sans connexion Internet.