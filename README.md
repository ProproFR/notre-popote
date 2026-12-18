# Notre popote

Planning de repas et liste de courses partagés entre deux personnes, avec la réserve, les notes des recettes, les prix estimés, la difficulté et les temps.
Site statique (GitHub Pages) + base Firebase Firestore pour la synchro en direct entre les téléphones.

## Nouveautés (décembre 2026)

- Mode cuisine pas à pas : grand texte, écran qui reste allumé, minuteurs repérés dans les étapes.
- Portions ajustables sur chaque fiche.
- Bouton ✓ « C'est cuisiné » dans la semaine, avec retrait de la réserve de ce qui est fini.
- Ajout de vos propres recettes (collection `custom`).
- Appli installable (manifest, icônes) et utilisable hors ligne (`sw.js`).
- Partage natif de la liste de courses.

## Refonte de l'interface (18 décembre 2026, 2e passage)

- Semaine : carte « Ce soir » en haut (ou une idée de plat si rien n'est prévu), jours passés repliés, un seul bouton ✓ et un menu ⋯ par repas (portions, autre idée, restes, changer de jour, retirer).
- En-tête compact : rond avec l'initiale (qui utilise le téléphone, état de la synchro, lien d'invitation).
- Fiche recette : barre du bas « Ajouter à la semaine » / « Cuisiner », ingrédients avant les notes.
- Courses : barre de progression, bouton flottant « Ranger N achats dans la réserve ».
- Corrections de données : « oignons nouveaux » n'est plus compté comme du veau, prix revus pour les vidéos sans quantités, deux faux « végé » retirés.

## Nouveautés (18 décembre 2026)

- Réserve : dates de péremption (onglet « Dates de péremption »), alerte et rangée « À finir vite ».
- Semaine : restes (🍱), changer un seul repas (↻), « Nos règles » (thème par soir, minimum végé et poisson, midis), rappels du jour et du lendemain, résumé de l'équilibre.
- Recettes : historique (« Pas fait depuis longtemps », « Vos classiques », nombre de fois cuisiné), prix estimé de nos propres recettes, ajout depuis un lien (données schema.org de la page, via un relais public si besoin) ou depuis un texte collé.
- Courses : suggestions (achats fréquents, produits finis), panier estimé, mode magasin plein écran avec l'ordre des rayons.
- Les réglages (`cfg-rules`, `cfg-order`) sont rangés dans la collection `plan`, et les achats fréquents (`f_…`) dans `shop` : pas de changement des règles Firestore.

## Fichiers

- `index.html` : l'application
- `recettes.json` : les 265 recettes (Instagram + classiques)
- `firebase-config.js` : la configuration Firebase à remplir
- `firestore.rules` : les règles de sécurité à coller dans Firebase
- `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` : installation sur l'écran d'accueil
- `sw.js` : fonctionnement hors ligne
- `.nojekyll` : indique à GitHub Pages de servir les fichiers tels quels

## Mise en route

### 1. Firebase (base de données partagée, gratuite)

1. Aller sur https://console.firebase.google.com et créer un projet « notre-popote » (Google Analytics : inutile, le désactiver).
2. **Build > Authentication > Commencer > Sign-in method** : activer **Anonyme**.
3. **Build > Firestore Database > Créer une base de données** : emplacement `europe-west` (par ex. `eur3`), démarrer en **mode production**.
4. Onglet **Règles** de Firestore : remplacer le contenu par celui de `firestore.rules`, puis **Publier**.
5. **Paramètres du projet (roue dentée) > Vos applications > icône Web `</>`** : nom « popote », sans Firebase Hosting. Copier l'objet `firebaseConfig` affiché.
6. Coller ces valeurs dans `firebase-config.js` à la place des `A_REMPLIR`.
7. **Authentication > Paramètres > Domaines autorisés** : ajouter `proprofr.github.io`.

### 2. GitHub Pages

1. Créer un dépôt `notre-popote` sur le compte GitHub (public) et y mettre ces fichiers (GitHub Desktop : glisser le dossier, Commit, Push).
2. Dépôt > **Settings > Pages** : Source « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. Le site sera en ligne à `https://proprofr.github.io/notre-popote/` après une minute.

### 3. Inviter Solène

Ouvrir le site, appuyer sur **Inviter** en haut : le lien copié contient le code du foyer. L'envoyer à Solène ; en l'ouvrant, son téléphone rejoint le même foyer et tout est partagé en direct.
Ce lien donne accès aux données du foyer : ne pas le publier.

Sur iPhone : Safari > Partager > « Sur l'écran d'accueil » pour avoir l'icône.

## Données et vie privée

Site personnel non commercial, non référencé (`noindex`), sans cookie de mesure d'audience ni publicité.
Les seules données stockées sont celles saisies dans l'appli (planning, réserve, courses, notes), dans Firestore, sous un code de foyer aléatoire.
La connexion anonyme Firebase est strictement nécessaire au fonctionnement (exemptée de consentement).
