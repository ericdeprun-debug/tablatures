# Guitare vers tablature

Application web qui écoute une guitare (micro ou fichier audio) et écrit la tablature : notes, accords simples, tempo automatique, métronome et relecture audio. Elle s'installe sur l'écran d'accueil de l'iPhone.

## Fichiers

- `index.html` : toute l'application (HTML, CSS, JavaScript)
- `manifest.webmanifest` : nom, couleurs et icônes de l'application installée
- `sw.js` : service worker (fonctionnement hors connexion après la première visite)
- `icons/` : icônes 180, 192 et 512 px

## Publier sur GitHub Pages

1. Créez un dépôt GitHub et envoyez-y tous ces fichiers à la racine, en gardant le dossier `icons`.
2. Dans le dépôt : **Settings → Pages → Build and deployment**. Choisissez **Deploy from a branch**, la branche `main` et le dossier `/ (root)`.
3. Après une minute, l'application est disponible à l'adresse `https://VOTRE-NOM.github.io/NOM-DU-DEPOT/`.

Le micro n'est autorisé qu'en HTTPS, ce que GitHub Pages fournit.

## Installer sur l'iPhone

1. Ouvrez l'adresse ci-dessus dans **Safari** (pas dans une autre application).
2. Touchez **Partager**, puis **Sur l'écran d'accueil**, puis **Ajouter**.
3. Lancez l'icône « Tablature » : l'application s'ouvre en plein écran. Autorisez le micro à la première écoute.

## Remarques

- Sur iPhone, le commutateur silencieux coupe la relecture et le métronome : désactivez-le pour les entendre.
- Les polices viennent de Google Fonts. Hors connexion, la page utilise les polices du système.
- Les mises à jour du site se récupèrent à l'ouverture suivante quand l'iPhone est en ligne.
