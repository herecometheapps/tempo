# Activer ton compte Tempo (≈ 20 minutes)

Sans compte, Tempo marche en mode démo : les données restent dans le navigateur.
Avec ce guide, tu crées ton propre espace en ligne (gratuit, chez Supabase) pour retrouver
tes données sur le Mac et le téléphone. Les recruteurs, eux, continuent de voir la démo.

## 1. Créer le projet Supabase
1. Va sur [supabase.com](https://supabase.com) › **Start your project** et crée un compte (le plus simple : « Continue with GitHub »).
2. Clique sur **New project**.
   - Name : `tempo`
   - Database password : clique sur « Generate a password » et garde-le dans un coin (tu n'en auras pas besoin dans Tempo).
   - Region : choisis une région en Europe (Paris ou Frankfurt).
3. Clique sur **Create new project** et patiente une à deux minutes.

## 2. Créer la table qui garde tes données
1. Dans le menu de gauche, ouvre **SQL Editor**.
2. Ouvre le fichier `supabase-setup.sql` (dans le dossier tempo), copie tout son contenu et colle-le dans l'éditeur.
3. Clique sur **Run**. Tu dois voir « Success. No rows returned ».

## 3. Dire à Supabase où vit ton appli
1. Menu de gauche › **Authentication** › **URL Configuration**.
2. Dans **Site URL**, mets l'adresse de ton appli : `https://herecometheapps.github.io/tempo/`
3. Clique sur **Save**. (C'est là que t'emmènera le lien de confirmation reçu par email.)

## 4. Récupérer les deux codes
1. En haut de la page du projet, clique sur le bouton **Connect**.
2. Copie la **Project URL** (elle ressemble à `https://abcdefgh.supabase.co`) et la **Publishable key** (elle commence par `sb_publishable_`).
   Tu les retrouves aussi dans **Project Settings › API Keys**.
3. Ouvre `config.js` et colle-les entre les guillemets :
   ```js
   window.TEMPO_CONFIG = {
     supabaseUrl: 'https://abcdefgh.supabase.co',
     supabaseKey: 'sb_publishable_xxxxxxxx',
   };
   ```
   Pas d'inquiétude, ces deux valeurs sont faites pour être publiques : tes données restent protégées par ton mot de passe et par les règles créées à l'étape 2.

## 5. Mettre à jour GitHub
Dans ton dépôt `tempo` › **Add file › Upload files**, glisse :
`index.html`, `config.js`, `supabase.js`, `sw.js` (et `README.md` si tu veux), puis **Commit changes**.
Attends une à deux minutes que la page se mette à jour.

## 6. Créer ton compte dans Tempo
1. Ouvre ton appli Tempo : un bouton **Se connecter** est apparu en haut à droite.
2. Entre ton email et un mot de passe, puis clique sur **Créer mon compte**.
3. Clique sur le lien reçu par email, reviens dans Tempo et **connecte-toi**.
4. Ton espace est vide et prêt : crée tes clients. (Si tu avais déjà saisi de vraies données sur cet appareil, Tempo te propose de les importer.)

## 7. Fermer les inscriptions (important)
Pour que personne d'autre ne crée de compte sur ton projet :
**Authentication › Sign In / Providers** › désactive **Allow new users to sign up** › **Save**.
Les visiteurs voient toujours la démo, et toi tu peux toujours te connecter.

## 8. Sur ton téléphone
Ouvre Tempo (l'appli installée sur l'écran d'accueil ou le lien dans Safari), touche **Se connecter**, et c'est tout : tes données arrivent.
La pastille verte sur ton initiale, en haut à droite, indique que tout est synchronisé (orange : en cours, rouge : problème de connexion).

## Bon à savoir
- Sur l'offre gratuite, un projet est mis en pause après une semaine sans activité. Si ça arrive, ouvre supabase.com et clique sur **Restore project**.
- Mot de passe oublié : dans Supabase › **Authentication › Users**, tu peux t'envoyer un lien de réinitialisation.
- Le bouton « Sauvegarder mes données » marche toujours : une sauvegarde de temps en temps ne fait pas de mal.
