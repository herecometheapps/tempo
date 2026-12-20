# tempo ⏱️

**Le suivi du temps qui donne envie.** Un petit outil pour designers freelances : un chrono par tâche, une couleur par client, et un récap mensuel qui calcule ce qu'il y a à facturer selon mes propres règles d'arrondi.

👉 **[Essayer la démo](https://herecometheapps.github.io/tempo/)** — rien à installer, pas de compte. L'appli est préremplie avec des clients fictifs.

![Écran Chrono](captures/chrono.png)

## Pourquoi

Suivre mon temps, c'est la tâche que je repousse toujours, et mon tableau Excel n'a jamais été joli. Les outils existants (Notion, Monday, Toggl…) sont efficaces mais froids. Je voulais une appli légère, colorée, presque ludique, que j'aie *envie* d'ouvrir.

## Ce qu'elle fait

- **Chrono** : je tape la tâche, je choisis le client, « C'est parti ». À l'arrêt, une pluie de confettis.
- **Catégories par client** : suivi sur trois niveaux, Client › Catégorie › Tâche (ex. Atelier Brume › Marketing/Ads › Black Friday), avec sous-totaux par catégorie dans le récap.
- **Ajout manuel**, au choix avec une simple durée (raccourcis 15 min, 1 h 30…) ou avec les horaires de début et de fin, et **relance d'une tâche** en un clic, navigation jour par jour.
- **Clients** : chacun a sa couleur, son emoji, son taux horaire et sa devise (€, $, £, CHF…), pour les clients à l'étranger.
- **Récap mensuel** : heures à facturer, montant, répartition par client et détail par tâche.
- **Règles de calcul réglables** : arrondi au ¼ h, ½ h ou à l'heure ; au-dessus ou au plus proche ; par session ou par tâche ; sessions trop courtes ignorées ; durée minimum facturée.
- **Export** CSV (compatible Excel) et PDF.
- **Installable sur téléphone** (Safari › Partager › « Sur l'écran d'accueil ») et utilisable hors connexion.
- **Deux modes** : une démo sans compte (les données restent dans le navigateur) et un compte personnel optionnel, synchronisé entre appareils via Supabase, protégé par des règles d'accès ligne par ligne.
- **Sauvegarde et restauration** : toutes les données dans un fichier, pour les mettre à l'abri ou passer d'un appareil à l'autre.

| Récap | Clients | Mobile |
|---|---|---|
| ![Récap](captures/recap.png) | ![Clients](captures/clients.png) | ![Mobile](captures/mobile.png) |

## Construit avec l'IA

J'ai conçu cette appli en binôme avec [Claude Code](https://claude.ai/code) : j'ai apporté l'idée, le besoin réel, les références visuelles et les retours de design ; Claude a écrit le code. Une façon d'explorer comment une designer peut passer de l'intention au produit fonctionnel sans intermédiaire.

## Technique

HTML, CSS et JavaScript sans framework ni étape de build, hébergé sur GitHub Pages. Compte et synchronisation optionnels avec [Supabase](https://supabase.com) (authentification par email, base Postgres avec Row Level Security) : voir `config.js`, `supabase-setup.sql` et `GUIDE-COMPTE.md`.
