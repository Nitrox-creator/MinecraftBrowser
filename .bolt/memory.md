# Project memory

## Product intent & audience

- Projet : site web autonome hébergeant Eaglercraft (moteur Minecraft en WebAssembly, jeu navigateur).
- Audience : joueurs sur Android et desktop ; usage mobile privilégié (installation type app).
- Objectif utilisateur : un moteur HTML unique et optimisé ; une vraie APK n'est pas produite par Bolt (limité aux sites web ; APK = canal Expo « mobile app »), l'utilisateur a été orienté vers PWA ou un projet Expo séparé.

## Brand personality & voice

- Expérience de type « application de jeu » : lancement direct, sans friction, plein écran.

## Visual design & UX direction

- App web installable (PWA) : manifeste intégré, icône dédiée, plein écran, sans barre d'adresse.
- Orientation verrouillée en paysage (exigence d'Eaglercraft) ; fond noir de chargement.
- Préférer : démarrage immédiat sans étape intermédiaire ; éviter : pages d'attente à téléchargement multi-parties (source d'échec supprimée).

## Decisions, constraints & rationale

- Fusion des 3 morceaux (`index.html.part1/2/3`) en un `index.html` autonome d'environ 74 Mo (jeu, sons, textures, décompresseur Brotli embarqué) : élimine le reassemblage côté client et les risques d'échec de téléchargement.
- Supprimés : les 3 fichiers morceaux et un fichier de vérification Google ; l'ancienne version reste dans l'historique des versions Bolt.
- APK native non générable ici : Bolt compile uniquement les projets Expo mobile ; deux options proposées — publication du site en PWA (déjà en place) ou projet Android/Expo séparé en WebView plein écran avec `eas build --platform android`.

## Open questions & assumptions

- L'utilisateur veut-il une guidance pas à pas pour créer une vraie APK signée via un projet Expo séparé ?
- Hypothèse : le mode PWA « Ajouter à l'écran d'accueil » suffit comme expérience mobile ; à confirmer selon ses retours.
- Hébergement/publication du site de ~74 Mo à valider (poids important pour le chargement initial).